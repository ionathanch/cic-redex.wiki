Judgements that have been replaced:
* `strict-positivity-cond` (by `strict-positivity`)
* `occurs-strictly-positively` (")
* `nested-positivity-condition` (")
* `valid-constructors` (by `constructor-type`, `valid-constructor`)

| Rule                              | Contract          | Description |
|-----------------------------------|-------------------|-------------|
| <=U                               | U U               | Subsort relations on `Prop`, `Set`, `Type i` |
| max-U                             | U U -> U          | Return the larger sort of the two |
| <=S                               | S S               | Substage relations (Def. 2.2) |
| normalize                         | Δ Γ e -> e        | Returns the given expression reduced to normal form |
| convert                           | Δ Γ e e           | Convertibility between two expressions (by alpha-equivalence, eta-expansion) |
| subtype                           | Δ Γ e e           | Subtyping rules (Fig. 2.1) |
| subtype-vector                    | Δ Γ V Θ Θ         | Subtyping rules for a sequence of terms given a sequence of polarities (Fig. 2.1) |
| valid-polarities                  | n V               | Length of polarities is the same as the number of parameters `n` |
| valid-parameters                  | Δ n t t           | Parameters of inductive type and constructor match in length and type |
| constructor-type                  | Δ D t             | Checks that `t` is a constructor type for inductive type `D` (Def. 2.11) |
| valid-constructor                 | Δ c               | Constructor definition is valid (Clauses I2, I4, I5, I6, I7, I9) |
| ~valid-constructors~              | Δ Γ               | Type of constructors are valid |
| wf                                | Δ Γ               | Global declarations are well-formed, i.e. inductive constructions are valid |
| type-infer                        | Δ Γ e -> t        | Return the type of the given expression |
| type-check                        | Δ Γ e t           | Checks that `e` can be assigned type `t` |
| {pos, neg}-{stage, term}          | Δ {s, x} e             | Positivity/negativity of stage and term variables (Fig. 2.2) |
| {pos, neg}-{stage, term}-vector   | Δ V {s, x} Θ           | Positivity/negativity of stage and term variables in a sequence of terms given a sequence of polarities (Fig. 2.2) |
| pos-context                       | Δ Γ V (x ...)     | Positivity of a given sequence of term variables in a context given a sequence of polarities |
| strict-positivity                 | Δ D t             | `D` occurs strictly positively in `t` (Def. 2.10) |
| strict-positivity-vector          | Δ V D Θ           | `D` occurs strictly positively in each strictly-positive parameter |
| strict-positivity-product         | Δ x Ξ             | `x` occurs strictly positively in each parameter type |
| ~strict-positivity-cond~          | Δ Γ D t           | Constructor type `t` satisfies positivity for inductive type `D` |
| ~occurs-strictly-positively~      | Δ Γ D t           | Inductive type `D` occurs strictly positively in type `t` |
| ~nested-positivity-condition~     | Δ Γ D t           | Constructor type `t` of inductive type `D` satisfies nested positivity condition |
| simple                            | Δ t               | Types of the form `Πx_1: t_1. ... Πx_n: t_n. t_(n+1)`, where `t_i` are simple types or fully-applied inductive types (Fig. 2.4) |
| simple-vector                     | Δ V Θ             | Given a vector of polarities and a vector of terms, the `i`th term has no free stage variables if the `i`th polarity is invariant, or is simple otherwise (Fig. 2.4) |
| elimable                          | Δ D U U           | ??? |
| check-motive                      | Δ Γ t D Θ e       | Given type `t` of the argument to a `case`, inductive type `D` of that argument, parameters `Θ` to `D`, and the type `e` of the `case`, check that the parameter in `e` has type `D` applied to `Θ` |
| check-methods                     | Δ Γ D t Θ (e ...) | Given return type `t` of a `case`, inductive type `D` of the argument to the `case`, parameters `Θ` to `D`, and `case` branches `e`, check that `e` has type `<arguments to constructor for D> -> t` |
| guard                             | Δ y D f (x ...) e | Guard condition for fixpoint `f` with body `e` |
| terminates                        | Δ e               | Expression `e` terminates |
| full-type                         | d -> D            | Return the name of full inductive type |
| ind-type                          | d -> D            | Return the name of the given inductive type |
| Γ-in                              | Γ x -> t          | Return the type of the given variable |
| Δ-type-in                         | Δ D -> t          | Return the type of the given inductive type |
| Δ-constr-in                       | Δ c -> t          | Return the type of the given constructor |