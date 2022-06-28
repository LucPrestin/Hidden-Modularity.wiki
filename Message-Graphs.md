TODO: update

**Description**

One way to find hidden modules is to look at who sends messages to whom and how often. This can be mapped in a directed edge weighted graph. An edge runs from the sender to the receiver. The edge weight corresponds to the number of messages the sender sends to the receiver. The higher the edge weights, the more likely it can be assumed that sender and receiver belong to the same semantic module in a given trace.

**Analyses so far**

So far, we have put the corresponding graphs into a d3-force simulation. In this case, communication participants normally repel each other. An edge in the underlying graph, however, becomes an attractive force. The resulting arrangement may allow conclusions to be drawn about modules.

**Thoughts**

It probably makes a difference how sender and receiver are stored in the graph. Currently we use three different variants: a string representation for which `asString` is called on the communication participant, the name of the object for which `name` is called on the communication participant, and the identity hash for which `identityHash` is called on the communication participant. All three provide different granularity. The identity hash is unique to each object, so can denote concrete objects. The name abstracts from it and usually indicates the class and for some objects also the identity hash. The string representation lies between the two variants. Also the string consists of the class and with some objects also the identity hash, however here more objects seem to be distinguished, than with the pure name. A detailed investigation remains to be done. In particular, the question of how all variants can be used to get different views of the same trace still needs to be evaluated.