# Laplan (Archived)

[日本語](README-ja.md)

This repository is archived. The early design documents on KDL declarations, Petri-net reachability synthesis, and 21-language bidirectional IR conversion have been removed from the default branch and preserved with full history on the [`archive/initial-concept`](https://github.com/barineco/laplan/tree/archive/initial-concept) branch.

As the underlying exploration deepened, the single monolithic IR draft was archived and its responsibilities were separated across the four active repositories below.

## Where to go next

### Theoretical foundations and minimal notation

[barineco-lab/epistemic-foundations](https://github.com/barineco-lab/epistemic-foundations) ([Site](https://barineco-lab.github.io/epistemic-foundations/)) presents the minimal set-and-map notation that separates namespace identity from logical dependencies, along with observation quotients and constructive residuals. Start from the [Guide](https://barineco-lab.github.io/epistemic-foundations/guide) and [Sets and Dependency Notation](https://barineco-lab.github.io/epistemic-foundations/foundations/sets-and-dependency-notation).

### Practical computational semantics and adapter foundation

[barineco/necoherence](https://github.com/barineco/necoherence) extracts the practical foundation for ordinary programs: typed validation, goal-derivation search, multi-language code generation, and the residual-preserving runtime state machine.

### Observation and quotient abstraction

[barineco/neco-quotient](https://github.com/barineco/neco-quotient) abstracts typed-map representation and one-step atomic transitions into observation quotients, providing Lean-verified refinement certificates, canonical encoding, and retention judgment.

### Current AT Protocol implementation and five-language SDKs

[barineco/neco-atproto](https://github.com/barineco/neco-atproto) builds AT Protocol crates, servers, CLI tools, goal and recipe composition, and five-language SDKs on top of those separated layers. See [Goals, recipes, and foundations](https://github.com/barineco/neco-atproto/blob/publish/docs/goals-and-foundations.md) for the motivating background.
