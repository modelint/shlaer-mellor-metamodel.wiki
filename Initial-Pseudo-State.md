Instances created by delegated creation (asynchronously) must make an initial transition into a [[Real State]]. The source of this initial transition is an _initial pseudo-state_.

The [[Delegated Create Action]] sends an initial event that must be received by the newly created instance in its Initial Pseudo State. The event must cause a transition into some Real State. Any other event that occurs in the Initial Pseudo State will be processed as a `Can't Happen' response. The `Ignore` response is not available from an Initial Pseudo State.

