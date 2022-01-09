A data flow diagram (DFD) consists of a set of one or more Processes and Flows.

A _process_ represents a unit of computation. When a process executes it takes any input data (provided by incoming Flows), performs its computation and then placed any output on outgoing Flows.

Some processes play the role of a data generator and take no input. Others play the role of a sink and produce no output. Most processes take input and produce output. Every process must read from or write to at least one Flow. In other words, there is no such thing as a process that takes in no data and produces no output.

The graphical notation for a DFD is a matter of personal preference. For our purposes we will use a labeled oval to represent a Process and an arrow to represent a Flow.

