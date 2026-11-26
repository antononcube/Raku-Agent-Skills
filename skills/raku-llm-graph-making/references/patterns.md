# LLM graph composition patterns

These patterns are distilled from `examples/*.raku` and `docs/Summarize-large-text.ipynb` in the `LLM::Graph` repository.

## Fan-out, then synthesis

Create several independent LLM nodes and a final node whose signature names all of them. With `:async`, independent branches can be submitted concurrently.

```raku
my %rules =
    Summary => sub ($Text) { "Summarize:\n\n$Text" },
    Topics => sub ($Text) { "List the main topics:\n\n$Text" },
    Critique => sub ($Text) { "Critique:\n\n$Text" },
    Report => {
        eval-function => sub ($Summary, $Topics, $Critique) {
            "# Report\n\n## Summary\n$Summary\n\n## Topics\n$Topics\n\n## Critique\n$Critique"
        }
    };
```

Use `eval-function` for `Report` when assembly itself needs no LLM generation.

## Large-text summarization pipeline

The notebook uses this shape:

```text
raw input -> input classification -> ingestion
                                  |-> title
                                  |-> summary
                                  |-> topics table
                                  |-> thinking-hats feedback
                                  `-> mind map
all derived artifacts ----------------> report -> optional export
```

Implementation decisions that matter:

- Classify `$_` as text, URL, or file path before ingestion.
- Keep I/O and parsing in `eval-function` nodes.
- Fan out independent analysis prompts from the ingested text.
- Assemble Markdown/HTML in one deterministic `Report` node.
- Make export conditional and terminal so ordinary evaluation has no unwanted file side effect.
- Allow expensive nodes, including the title, to be preassigned through `.eval({...})` for partial evaluation and testing.
- Strip fenced JSON or HTML markers before parsing or embedding model output.
- Ask for structured output explicitly and validate it before downstream conversion.

Do not copy the notebook's `shell "open ..."` behavior into automation unless the user explicitly wants the generated file opened.

## Input propagation and overrides

External inputs appear as parameters that do not match node names. The positional graph input is `$_`.

```raku
TypeOfInput => sub ($_) { ... },
IngestText => {
    eval-function => sub ($TypeOfInput, $_) { ... }
},
Title => {
    eval-function => sub ($IngestText, $with-title = Whatever) {
        $with-title ~~ Str:D ?? $with-title !! derive-title($IngestText)
    }
}
```

Named values matching node names override those node results. This enables inexpensive topology and downstream tests without invoking upstream LLMs.

## Conditional branches

Attach `test-function` to the node being gated. Its dependencies are separate from computation dependencies:

```raku
RussianPoem => {
    eval-function => sub { llm-synthesize('Write a short poem.') },
    test-function => sub ($with-russian) {
        $with-russian ~~ Bool:D && $with-russian
            || $with-russian.Str.lc eq any(<true yes>)
    }
}
```

Downstream nodes must tolerate a skipped branch's `Nil` result.

## Bounded iterative revision

Use a cyclic graph when the feedback relationship itself is part of the workflow. The loop anchor holds the evolving state; it is initialized from an acyclic upstream node and must have a finite `max-iterations`.

```raku
my %rules =
    Draft => {
        eval-function => sub ($idea) { "draft:$idea" }
    },
    Critique => {
        eval-function => sub ($Refine) {
            $Refine.ends-with('!') ?? 'APPROVED' !! 'add emphasis'
        }
    },
    Refine => {
        eval-function => sub ($Refine, $Critique) {
            $Critique eq 'APPROVED' ?? $Refine !! "$Refine!"
        },
        initial-value => sub ($Draft) { $Draft },
        termination-function => sub ($Critique) { $Critique eq 'APPROVED' },
        max-iterations => 4
    },
    Report => {
        eval-function => sub ($Refine) { "report:$Refine" }
    };

my $graph = LLM::Graph.new(%rules, :!async);
$graph.eval(idea => 'scooter');
say $graph.nodes<Report><result>;
say $graph.nodes<Refine><iteration-count>;
say $graph.nodes<Refine><termination-reason>;
```

The execution order is `Draft` once, then `Refine -> Critique -> Refine` until the critic approves or the bound is reached. Do not put loop controls on `Critique`: a cycle has one anchor and one feedback point. Use an external loop only when the iterations require caller-driven changes to configuration or inputs between `.eval` calls.

## List mapping

Use `listable-llm-function` when one prompt should be independently applied to each element. Use `llm-function` when the whole list belongs in one request. The former returns an ordered list of results; the latter returns one model response.

## Testing strategy

1. Replace LLM-producing nodes with `eval-function` stubs or preassign their results.
2. Validate `node-spec-errors` and call `create-graph`. For cycles, verify the single anchor, positive bound, feedback path, and the initializer/terminator dependencies.
3. Inspect edges and render a plot.
4. Test conditional false/true paths and missing optional inputs.
5. Test final assembly with canned structured outputs. For cycles, test both early termination and `max-iterations` exhaustion, including the recorded reason and count.
6. Only then run live model calls, ideally evaluating the smallest necessary terminal-node set.

