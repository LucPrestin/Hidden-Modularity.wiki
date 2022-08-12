The Communicator Graph uses the following mapping between the trace data and the visualization parameters:

<img src="https://user-images.githubusercontent.com/40767277/184371064-3a83c8d8-1a34-4b31-b933-8c3c65ca5832.png" height=300px>

The communicating objects are aggregated to their class. For each class a node with corresponding **label** is created. The **color** is used to show the communicating objects' class membership to a package. 

The senders and receivers are used to calculate the edges between the nodes. This then indirectly affects the size and distance of the nodes. The **size** of the nodes is calculated using the number of incoming and outgoing edges. The **distance** is based on the edge weights. In general, all nodes repel each other. However, those nodes with an edge between them are pulled together with a force equal to the edge weight.

**Example**:

<img src="https://user-images.githubusercontent.com/40767277/184377518-67884bda-b076-4efe-bb68-22e21f4a7a6f.png" height=400px>

The example is taken from the scenario [Opening a Morph in the World](Opening-a-Morph-in-the-World).