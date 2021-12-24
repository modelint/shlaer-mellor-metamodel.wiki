## Path

Given an Instance Flow, a destination Class in the same Domain may be reached by traversing one or more Relationships. A Path specifies a sequence of contiguous Relationships leading to the destination Class which, in some cases, may be the same as the origin Class (the one that types the source Instance Flow).

Rather than characterize a Path as a type of navigation Action, we can think of it as an aspect of the Class Model. There are a finite number of navigation paths within any given Domain. For model execution purposes, we are interested only in those accessed in some Activity. In fact, one can imagine defining an alias for a defined Path and then accessing it from multiple Actions in the same Domain.

### Identifiers
1. **Name** + **Domain**
2. **Alias** + **Domain**

### Attributes

#### Name
The name composed as a series of relationship numbers leading to a destination Class using a standard delimiter such as `/`. The delimiter may be stripped out and substituted to suit any particular action language notation.

If you are using Scrall notation, a name might be initialized as `/R5/R7/R18/Cabin`. 

Type: Path Name

#### Alias

A descriptive name to make the Action Language more readable. This can particularly useful for long, commonly accessed Paths.

Type: Path Alias