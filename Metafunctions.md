### Case Metafunctions
| Function | Contract | Description |
|----------|----------|-------------|
| select-method | Δ c (e ...) -> e | Given the `i`th of `n` constructors `c` and `n` methods `e`, return the `i`th method |
| reduce | Δ Γ e -> e | Return the given expression reduced to normal form |
| split-methods | Δ D (e ...) -> (((x ...) e) ...) | For each `i`th method `e`, call `split-method D n e`, where `n` is the number of arguments in the `i`th constructor |
| split-method | D n e -> ((x ...) e) | Given a method `λx_1: t_1. ... λx_n: t_n. e`, return `((x_1 ... x_n) e)` |

### Stage Metafunctions
| Function | Contract | Description |
|----------|----------|-------------|
| base | S -> S | Return the base stage variable of a given stage expression.
| no-free-stage-vars | e -> #t or #f | Returns whether an expression contains free stage variables (i.e. any stage variables, since we have no stage variable contexts) |
| full-types-only | e -> #t or #f | Returns whether the inductive types in an expression are annotated with ∞, i.e. are all full types |
| erase-to-bare | Δ e -> e | Return the given expression with all stage annotations bare |
| erase-to-position | Δ s e -> e | Return the given expression with stage annotations changed to `*` if its base was `s` and bare otherwise |

### `V` Metafunctions
| Function | Contract | Description |
|----------|----------|-------------|
| pos-neg-variables | V ((x : t) ...) -> (x ...) | Given a sequence of polarities and type assignments, return the variables corresponding to positive or negative polarities |
| strictly-positive-variables | V ((x : t) ...) -> (x ...) | Given a sequence of polarities and type assignments, return the variables corresponding to strictly positive polarities |

### `Δ` Metafunctions
| Function | Contract | Description |
|----------|----------|-------------|
| Δ-in-dom | Δ D -> #t or #f | Return whether `D ∈ Δ` |
| Δ-in-constructor-dom | Δ c -> #t or #f | Return whether `c` is the constructor of some inductive type `D ∈ Δ` |
| Δ-ref-parameter-count | Δ D -> n | Return the number of parameters of the given inductive type |
| Δ-constructor-ref-parameter-count | Δ c -> n | Return the number of parameters of the given constructor |
| Δ-constructor-ref-non-parameter-count | Δ c -> n | Return the number of arguments of the given constructor |
| Δ-ref-polarities | Δ D -> V | Return the vector of polarities of the given inductive type |
| Δ-key-by-constructor | Δ c -> D | Return the inductive type of the given constructor |
| Δ-ref-by-constructor | Δ c -> (D : n V t Γ_c) | Return the inductive definition of the given constructor |
| Δ-ref-constructor-map | Δ D -> ((c : t) ...) | Return a map from constructors to their types for the given inductive type |
| Δ-ref-constructors | Δ D -> (c ...) | Return a list of constructors of the given inductive type | 
| Δ-ref-constructor-type | Δ c -> t | Return the type of the given constructor |
| Δ-ref-index-Ξ | Δ D Θ -> Ξ | Given an inductive type `D: T` and parameter arguments `ps`, return `T` applied to `ps`, leaving a product of the arguments of `D` with a hole at the innermost product body where the type of the fully-applied inductive type should be; e.g. For a sized vector `Vec: Set -> Nat -> Set`, this would be `Πn: Nat. hole` |
| Δ-constructor-ref-index-Ξ | Δ c Θ -> Ξ | Given a constructor `c: T` and parameter arguments `ps`, return `T` applied to `ps`, leaving a product of the arguments of `D` with a hole at the innermost product body where the fully-applied inductive type should be; e.g. For a sized vector with constructor `cons: (A: Set) -> (n: Nat) -> A -> Vec A n -> Vec A (S n)`, this would be `Πn: Nat. Πa: A. Πv: Vec A n. hole` |
| take-indicies (sic) | Δ D/c Θ -> Θ | Given parameters and arguments of an inductive type or a constructor type, return only the arguments |
| take-parameters | Δ D Θ -> Θ | Given parameters and arguments of an inductive type, return only the parameters |
| Ξ-take-indices | Δ D/c Ξ -> Ξ | Given parameters and arguments of an inductive type or a constructor type as a product context, return only the arguments |
| Ξ-take-parameters | Δ D/c Ξ -> Ξ | Given parameters and arguments of an inductive type or a constructor type as a product context, return only the parameters |
| take-parameters-indices | Δ D/c (e ...) -> ((e ...) (e ...)) | Given parameters and arguments of an inductive type or a constructor, split them into the parameters and the arguments |

### Auxiliary Metafunctions
| Function | Contract | Description |
|----------|----------|-------------|
| I@-to-@ | D t -> t | Given a variable `D` and a term `t`, where `(I@ (D S) e ...)` occurs in `t`, replace it with an application `(@ ... (@ D e) ... e)` |
| free-variable | (any ...) x -> x | Return a variable name with given name as a prefix, guaranteed to not be bound in any of the given contexts |
| Ξ-build | ((x : t) ...) -> Ξ | Given `(x_1 : t_1) ... (x_n : t_n)`, return `Πx_1: t_1. ... Πx_n: t_n. hole` |
| Ξ-apply | Ξ e -> (in-hole Θ e) | Given `Πx_1: t_1. ... Πx_n: t_n. hole` and an expression `e`, return `Πx_1: t_1. ... Πx_n: t_n. e x_1 ... x_n` |
| Ξ-flatten | Ξ -> ((x : t) ...) | Given `Πx_1: t_1. ... Πx_n: t_n. hole`, return `(x_1 : t_1) ... (x_n : t_n)` |
| Ξ-length | Ξ -> n | Return the number of parameters in the given product context |
| Ξ-drop | Ξ n -> Ξ | Drop the `n` outermost products |
| Ξ-take | Ξ n -> Ξ | Take the `n` outermost products |
| Θ-build | (e ...) -> Θ | Given `(e_1 ... e_n)`, return `(@ (@ hole e_1) ... e_n)` |
| Θ-flatten | Θ -> (e ...) | Given `((@ hole e_1) ... e_n)`, return `(e_1 ... e_n)` |
| Θ-length | Θ -> n | Return the number of arguments in the given application context |
| Θ-drop | Θ n -> Θ | Drop the `n` innermost applications |
| Θ-take | Θ n -> Θ | Take the `n` innermost applications |
| drop | (e ...) n -> (e ...) | Drop the first `n` terms
| take | (e ...) n -> (e ...) | Take the first `n` terms |
| instantiate | t Θ -> t | Given a product type `Πx_1: t_1. ... Πx_n: t_n. U` and an application context `((@ hole e_1) ... e_n)`, return `U{x_1/e_1, ..., x_n/e_n}` |