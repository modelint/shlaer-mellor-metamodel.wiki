An optional short name for a class.

A typically shorter name especially useful when the Name is particularly long. useful for referring to instances of a Class in a simulation, naming Events on a state chart and any other situation where an abbreviated label is desirable.  For example:

`my aircraft .= /R1/AC( Tail number: in.ID )`

as opposed to the slightly longer

`my aircraft .= /R1/Aircraft( Tail number: in.ID )`

The second example is preferable in the example above since it is easier to read. But a really long name such as `Aircraft In Attack Formation' might work better with an abbreviation such as `AC_ATTACK`.

An alias is optional since some developers may wish to just use full class names universally, or most of the time, and not bother with devising a set of aliases. Here the full name is used instead:

Consequently, this attribute cannot take part in a uniqueness constraint since many Alias values may be blank (and, hence, duplicate) in any given metamodel population. This also means that where Aliases are employed, there is the possibility 
of seeing duplicate labels.

### Identifiers
1. Name

### Attributes
#### Name

A short name.

Type: Alias Name