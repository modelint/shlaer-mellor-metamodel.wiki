_mint.sm-meta.system.tn.2 / Leon Starr / Version 0.1.0 / 22-7-1 in progress_

Now let's take a look at some of the bridging requirements in the [Elevator Case Study](https://github.com/modelint/elevator/wiki).

We will focus our attention on the bridge between the Elevator Management Application domain and the UI domain since it appears to be a target rich environment for implicit bridging.

Here is a summary of the existing explicit bridging between our two domains:

[[images/bridge-subsystem/tn-2-10.png]]

When the Transfer Assigner enters the state `Check for active floor service` it invokes the following external entity operation:

    UI.Cabin arrived( Shaft, direction: /R53/Cabin.Travel direction )

To do this implicitly, we must map the state entry to, what exactly? For the physical interface, the UI might trigger an audible tone and illuminate an arrow pointing in the announced direction. It might do other things. Since we don't really know, the safest thing is to map state entry to the invocation of a client facing external entity operation.
