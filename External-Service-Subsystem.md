_mint.sm-meta.action.td.19 / Leon Starr / 2025-9-18 / Version 0.1.1_

Andrew Mangogna and I are working on an improved definition of bridging within a [[System]] that puts the emphasis on implicit mappings from one Domain to another.

An implicit mapping example might be an instance entering a State which automatically triggers a response in some other Domain. For example, a elevator cabin door instance enters a certain state in the elevator management domain triggering a physical signal or command to be generated in the signal IO Domain which opens the correponding real world door.

An explicit mapping, on the other hand, would be a named event or operation (asynchronous or synchronous service) invoked aa an [[Action]] in an [[Activity]] that is realized in an external Domain.

In the process, we have done away with Shlaer-Mellor external entities, but retained the original intentions.

This subsystem is work in progress representing what we need in a Domain to support both implicit and explicit bridging solutions.

Expect many updates.

Relationship numbering range: R1250-1274

#### [Class Diagram](https://github.com/modelint/shlaer-mellor-metamodel/blob/main/action-language-metamodel/external-service-subsystem/external.pdf)

##### Class descriptions
+ [[External Entity]]
+ [[External Event]]
+ [[External Operation]]
+ [[External Operation Output]]
+ [[External Service]]
+ [[External Signal Action]]
+ [[External Signal Parameter]]
+ [[Operation Call]]
+ [[Operation Call Output]]
+ [[Operation Call Parameter]]
+ [[Service Response]]



##### Relationship descriptions
+ [[R1275]]
+ [[R1276]]
+ [[R1277]]
+ [[R1278]]
+ [[R1279]]
+ [[R1280]]
+ [[R1281]]
+ [[R1282]]
+ [[R1283]]
+ [[R1284]]
+ [[R1285]]
+ [[R1286]]
+ [[R1287]]
+ [[R1288]]
