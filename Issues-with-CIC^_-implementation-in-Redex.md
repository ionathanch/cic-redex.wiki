### Problems: 
* Arbitrarily-deep stages must be allowed. For instance, `constr` requires that the type of a constructor have the successor stage of its arguments, so something like `s z` must have type `Nat^(^^s)` for some stage `s` since `z` must have type `Nat^(^s)`.
* Typing judgements must be implemented as type _checking_ and not type _inference_. In an application, for instance `(λx: Nat. x) z`, inferring the abstraction and the argument would types with unrelated stages `Πx: Nat^s. Nat^s` and `Nat^r`. Without stage constraint collection, there is no way to resolve stage relations unless the correct stages were all provided.
* Entire judgement trees must be provided, not just a term and its type. In the example above, there is no way of ensuring that the abstraction parameter and the argument have the correct stages in their types without explicitly providing them.

### Resolutions:
* Implement all typing judgments as `type-check` (with no outputs).
* Alter the grammar so that every abstraction must carry its type with the correct stages so that applications where it is used will be valid. Other terms may have to carry their types as well (e.g. to play nice with `conv`, or where sorts used to be inferred).