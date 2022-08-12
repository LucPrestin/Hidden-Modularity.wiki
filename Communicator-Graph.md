The Communicator Graph uses the following mapping between the trace data and the visualization parameters:

<img src="https://user-images.githubusercontent.com/40767277/184371064-3a83c8d8-1a34-4b31-b933-8c3c65ca5832.png" height=300px>

The communicating objects are aggregated to their class. For each class a node with corresponding **label** is created. The **color** is used to show the communicating objects' class membership to a package. 

The senders and receivers are used to calculate the edges between the nodes. This then indirectly affects the size and distance of the nodes. The **size** of the nodes is calculated using the number of incoming and outgoing edges. The **distance** is based on the edge weights. In general, all nodes repel each other. However, those nodes with an edge between them are pulled together with a force equal to the edge weight.

**Example**:

<img src="https://user-images.githubusercontent.com/40767277/184377518-67884bda-b076-4efe-bb68-22e21f4a7a6f.png" height=400px>

The example is taken from the scenario [Opening a Morph in the World](Opening-a-Morph-in-the-World). Involved are, among others, the morph itself, assigned to the morph node, and objects of the Rectangle class, which in turn use points, assigned to the corresponding classes. 

`Morph`, `MorphExtension`, `BorderStyle` etc. have the same color, because they all belong to the `Morphic` package. Likewise, `Rectangle` and `Point` are from the same package: `Graphics`.

Most messages are sent to or from objects of the `Rectangle` class. This can be seen by the size of the node.

When interpreting the distance one has to be careful. Just because two nodes are next to each other does not mean that there were messages between them. Conversely, a long distance does not necessarily mean that there was a message. Especially for small or strongly connected graphs, the layouting may not always be able to respect this for all nodes. This can be seen if we draw the edges of the example:

<img src="https://user-images.githubusercontent.com/40767277/184379988-32ac4fd1-5c7b-4415-9854-75896f0c3134.png" height=400px>

For example, `Color` is located right next to `Error` and `ExceptionSet`, but has no edge to it. The only edge is to the morph. `PasteUpMorph` and `Morph` are quite far from each other, but have a direct edge to each other.

Nevertheless, and this graph can help to detect clusters of cooperating classes. An example here would be the scenario [Fetching the Google Website](Fetching-the-Google-Website).