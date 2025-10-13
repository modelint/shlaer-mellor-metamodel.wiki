If a signal is to be generated at some point in the future specified by a [[Delivery Time]], then a Cancel Delayed Signal Action specifies that such a signal is to be canceled.

Let's say, for example, that we previously executed the Scrall statement:

    Check temperature -> me @control interval

We could later do this:

    Check temperature *> me

which cancels the signal emission so that the delayed Event does not occur.

### Identifiers
1. ID + Activity + Domain

### Attributes

No non-referential attributes.