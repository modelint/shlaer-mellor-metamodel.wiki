A collection of computational operations that taken together yields a single named result ia an *assignment*.

When describing an Activity textually in a language such as Scrall, we typically use local variables to collect intermediate results.

Consider an example assignment in Scrall:

    destination heights #= ((requested stops.(Floor, Shaft) + requested floors) ## Floor[Name >> Floor]).(Floor, Height)

Here we are using the `#=` table assignment operator to place a table value in the `destination heights` variable.