Conditional logic such as a [[Decision Action]] or a [[Switch Action]] may yield the same Labeled Flow, but with a different input depending on the condition (true/false) or (case) that was enabled during execution. The Gate Action lets us funnel two or more mutually exclusive Data Flow inputs into a single labeled output flow. Consider this example:

```
^dir? {
    _up:
        // Get the lowest floor at or above the cabin
        nearest dest ||= destination heights(Height >= current floor height)(1, ^-Height)
    _down:
        // Get the highest floor below the cabin
        nearest dest ||= destination heights(Height < current floor height)(1, ^+Height)
}
```


### Identifiers
1. ID + Acitivty + Domain
2. Output flow + Activity + Domain

### Attributes

No non-referential attributes.