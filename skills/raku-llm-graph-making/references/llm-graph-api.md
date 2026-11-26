# LLM::Graph working reference

## Minimal graph

```raku
use LLM::Graph;

my %rules =
    Draft => sub ($topic) { "Write a short draft about $topic." },
    Polish => sub ($Draft) { "Polish this draft:\n\n$Draft" },
    WordCount => {
        eval-function => sub ($Polish) { $Polish.words.elems }
    };

my $graph = llm-graph(%rules, :async, :progress);
$graph.eval({ topic => 'dependency graphs' });
say $graph.nodes<Polish><result>;
say $graph.nodes<WordCount><result>;
```

`Draft` depends on the external input `topic`; `Polish` depends on `Draft`; and `WordCount` depends on `Polish`. Dependencies are inferred from callable parameter names.

## Node forms

| Form | Meaning |
|---|---|
| `Name => "prompt"` | Static LLM prompt |
| `Name => ["part 1", "part 2"]` | Multipart static LLM prompt |
| `Name => sub ($Input) { ... }` | Build a prompt from dependencies, then submit it to the LLM |
| `Name => { eval-function => sub ($Input) { ... } }` | Run ordinary Raku code; do not automatically LLM-submit its result |
| `Name => { llm-function => $function }` | Invoke an explicit `LLM::Function` or compatible callable |
| `Name => { listable-llm-function => sub ($items) { ... } }` | Invoke once per element of exactly one list input and preserve result order |

Detailed specs may additionally contain `test-function`, `initial-value`, `termination-function`, `max-iterations`, `input`, and `test-function-input`. The implementation normally infers inputs from signatures; use explicit input fields only when inference cannot express the intended dependency.

Aliases accepted during normalization are `eval-sub`, `llm-sub`, `listable-llm-sub`, and `test-sub`, but prefer canonical keys in new code.

## Dependency inference

- A parameter `$Foo`, `@Foo`, or `%Foo` refers to node or external input `Foo`.
- `$_`, `@_`, and `%_` refer to the positional graph input.
- Parameters of `test-function`, `initial-value`, and `termination-function` also produce edges. The latter two are separate loop-control dependencies.
- Defaulted parameters allow an input to be optional, for example `sub ($Title, $with-title = Whatever)`.
- Node names are case-sensitive. Prefer identifier-friendly names and match them exactly in signatures.
- `create-graph` accepts valid bounded cycles and rejects cycles that do not satisfy the loop rules below.

Inspect topology without invoking any node:

```raku
die $graph.node-spec-errors.join("\n") unless $graph.has-valid-node-specs;
$graph.create-graph;
.say for $graph.graph.edges(:dataset);
```

When the topology depends on the names of supplied inputs, pass representative values:

```raku
$graph.create-graph('', { topic => 'sample', with-export => False });
```

## Cyclic graphs

Use a cycle for stateful bounded refinement, retries, or actor-critic feedback. Dependencies are still inferred from parameter names. A node that receives itself, directly or through other nodes, is a feedback loop.

Every cyclic strongly connected component must have exactly one **anchor**. Put all loop controls on it:

- `initial-value => sub (...) { ... }` produces the state before the first iteration;
- `max-iterations => PositiveInt` bounds the number of anchor updates and is required;
- `termination-function => sub (...) { ... }` is optional and stops after an iteration when it returns a true value.

The anchor must be the only node in that component with loop controls. Removing it must leave an acyclic body; this gives the evaluator one unambiguous feedback point. A self-loop has an empty body and is therefore valid.

```raku
my %rules =
    Refine => {
        eval-function => sub ($Refine) { $Refine ~ '!' },
        initial-value => sub ($seed) { $seed },
        termination-function => sub ($Refine) { $Refine.chars >= 8 },
        max-iterations => 4
    };

my $graph = LLM::Graph.new(%rules, :!async);
$graph.eval(seed => 'draft');
say $graph.nodes<Refine><result>;
say $graph.nodes<Refine><iteration-count>;
say $graph.nodes<Refine><termination-reason>; # termination-function or max-iterations
```

`initial-value` runs once. Each pass then recomputes the body, updates the anchor, and calls `termination-function` with the completed pass values. A named value matching the anchor, such as `$graph.eval(seed => 'draft', Refine => 'starting point')`, replaces the initializer's result for that run but still performs the bounded loop.

An actor-critic loop has the same shape: `Critique` depends on `Refine`, while the anchored `Refine` depends on `Critique` and initializes from an acyclic `Draft` node. Put the approval check in `Refine`'s `termination-function`, usually depending on `Critique`.

## Construction and evaluator configuration

Equivalent constructors:

```raku
my $g1 = LLM::Graph.new(%rules, llm-evaluator => $evaluator, :async, :progress);
my $g2 = llm-graph(%rules, llm-evaluator => $evaluator, :async, :progress);
```

Asynchronous evaluation is the default. Independent prompt branches can therefore run concurrently. Disable it with `:!async` when deterministic synchronous behavior is needed.

Use `llm-configuration(...)` from `LLM::Functions` or `LLM::Tooling` according to the installed package API, then pass the resulting evaluator/configuration as shown by the local examples. Keep credentials out of source files.

## Evaluation and partial evaluation

Evaluate terminal nodes:

```raku
$graph.eval({ topic => 'Raku' });
```

Evaluate only selected nodes:

```raku
$graph.eval({ topic => 'Raku' }, 'Summary');
$graph.eval({ topic => 'Raku' }, <Summary TopicsTable>);
```

Supply the positional input:

```raku
$graph.eval('large text');
# Equivalent explicit form:
$graph.eval({ '$_' => 'large text' });
```

Preassign any node result to skip its computation and allow downstream evaluation:

```raku
$graph.eval({
    '$_' => $text,
    TypeOfInput => 'Text',
    Title => 'A supplied title'
});
```

The graph object is callable, so `$graph(...)` delegates to `.eval(...)`, but prefer `.eval` when clarity matters.

## Conditions, listable nodes, and caching

Conditional node:

```raku
Export => {
    eval-function => sub ($Report) { spurt 'Report.md', $Report },
    test-function => sub ($export = False) {
        $export ~~ Bool:D && $export
    }
}
```

Listable node:

```raku
NameMap => {
    listable-llm-function => sub ($_) {
        llm-synthesize("Write $_ in full letters.")
    }
}
```

A listable function requires exactly one list-valued node input, or a list positional input. Calls are concurrent and output order follows input order.

Results are cached in each node's `result` field. Reset all or selected nodes before recomputation:

```raku
$graph.clear;
$graph.clear('Summary');
$graph.clear(<Summary Report>);
```

Access results with `$graph.nodes<Summary><result>`. A conditionally skipped node records `Nil`.

Cyclic components reset their own per-run state when evaluated. Their anchor exposes `iteration-count` and `termination-reason` after a run; use those fields to diagnose whether it converged or exhausted its bound.

