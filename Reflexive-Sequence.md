A _reflexive sequence_ can be defined if the input to the Iteration Action is a Multiple Instance Flow of references to instances of a Class with a reflexive, one to one Binary Association on it,

(By 'reflexive' we mean that each side of the association is defined on the same Class).

If the association is 1:1 (unconditional on both sides such that a cycle is formed with the last instance in the sequence referring back to the first, iteration will stop on the last instance. In other words, an instance will be appear in the iteration exactly once.

If the association is conditional on one or both sides and there are gaps in the sequence, ordering is guaranteed only among related instances.

For example, let's say we find this broken sequence among the following set of input instances:

    a, b, c ... r, s ... f ... g, h, i

(where ... indicates a gap in the sequence)

During iteration we know that we will iterate on instance `a` before `b` and `b` before `c`. But we do not know if `r` and then `s` will be processed before `a`. Or maybe `g`, `h`, and `i` will go first, then `f`, then `a`, `b`, `c` and then `r` and `s`.

### Identifiers
1. Iteration action + Activity + Domain

### Attributes

No non-referential attributes