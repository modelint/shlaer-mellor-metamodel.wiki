_mint.sm-meta.action.tn.11 / Leon Starr / Version 0.1.0 / 22-8-10_

## Parse elevator action language

Here we stress test our action language subsystem by roughly parsing some Scrall taken from the Elevator Case Study
and see if it can be accommodated.

### Cabin.Estimated delay 

This is a method on the Cabin class. Starting with the first line...

    calling fname, calling height = Floor( Name: in.calling floor ).(Name, Height)

We break this into a few pieces. Let's start with the incoming parameter value:

    in.calling floor

This is a scalar flow feeding into a selection criteria.

It is matched against an attribute so we have:

    <attr> <relop> <scalar flow>

A tuple flows out of a single 
Two scalar flows are output from a selection action.

The selection action component is:

    Floor( Name: in.calling floor )

So we are selecting based on the `Floor.Name` attribute with an input Scalar Flow which happens to be an input 
parameter `in.calling floor`.


