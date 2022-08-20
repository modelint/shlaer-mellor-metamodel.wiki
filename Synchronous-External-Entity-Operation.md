A _synchronous external entity operation_ corresponds to the bridge operation defined in
[\[MB\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mb-executable-uml-a-foundation-for-model-driven-architecture-stephen-mellor-mark-balcer-addison-wesley-2002)
.

In 
[\[EE\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ee-notes-on-external-entities-in-xuml-organizing-and-understanding-bridging)
 _A Synchronous interaction blocks further execution of the invoking activity until the interaction is completed._

In the Elevator Case Study, for example, there is a need to determine immediately whether a moving `Cabin`
can stop at a given floor. The Synchronous `Stop here` Operation makes it possible to obtain an immediate yes-no answer.

It looks like this in Scrall:

    stop possible = CABIN.Stop here( destination : requested floor )

In this example, the assignment action blocks until a boolean value is returned with the destination recomputed in 
the `Transport` domain in the case of a returned true value.

Also pointed out in [EE]:
_The time nature of an interaction, i.e. whether it’s synchronous or asynchronous, is strictly from the viewpoint of
the invoking domain. The implementation is free to use any technique to implement the interaction as long as the
viewpoint of the invoking domain is maintained. So, synchronous interactions may be implemented by asynchronous
implementation mechanisms as long as the expected perception by the invoking domain is maintained._

### Identifier

1. ID + Domain
2. Name + External Entity + Domain

### Attributes

No non-referential attributes