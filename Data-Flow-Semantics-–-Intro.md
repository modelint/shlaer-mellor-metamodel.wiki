A complete, executable Shlaer-Mellor domain is modeled in three facets: Class Model, State Models and Actions.

When we talk about Actions we typically think about the computational text written inside of a State in its Activity compartment. Here is one such example taken from the Air Traffic Controller state machine in the book Models to Code (MTC).

[[images/mint-sm-meta-action-tn-3-image-10.png]]

The example above is a State Activity and there are other possible uses of action language such as a Class Method Activity or External Entity Operation.

The action language is written in Scrall (an improved version since the MTC edition example). I will assume you are unfamiliar with it and explain the syntax as we proceed. Feel free to re-imagine the text in whatever action language you currently use. The syntax of any particular action language will quickly become irrelevant though since we are going to focus on the underlying execution and data flow semantics.

In other words, we want to answer a few questions:

1. What 