Conditional logic such as a [[Decision Action]] or a [[Switch Action]] may yield the same Labeled Flow, but with a different input depending on the condition (true/false) or (case) that was enabled during execution. The Gate Action lets us funnel two or more mutually exclusive Data Flow inputs into a single labeled output flow. Consider this Switch Action example:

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
The tuple flow labeled `nearest dest` received a different value depending on the enumerated `_up` or `_down` value of the `dir` input parameter.

So we need a way to show that a single tuple flow is output from this switch, but with a conditional input source. In the activity data flow diagram extract of the switch and its cases, a Gate Action `ACTN16` outputs the conditional input. 

[[images/action/gate_action_10.png]]

### Identifiers
1. ID + Acitivty + Domain
2. Output flow + Activity + Domain

### Attributes

No non-referential attributes.