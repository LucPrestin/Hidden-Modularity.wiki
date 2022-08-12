The Method Category Graph uses the following mapping between the trace data and the visualization parameters:

<img src="https://user-images.githubusercontent.com/40767277/184424636-3c29bc4a-d982-44ca-8566-9e2f089014ab.png" height=300px>

The communicating objects are more or less ignored. 

We aggregate based on the method sent. Each method has a category that it belongs to. These are what we aggregate on. For each category we create a node with a **label**. Since we aggregate method categories over all classes that occur, setting the **color** based on the communicating objects (as we do in the [Communicator Graph](Communicator-Graph)) makes no sense. Accordingly, this visual parameter is not used. Normalization means that we aggregate certain categories. For instance, there are 20 subcategories of `accessing` alone, which we combine.

The senders and receivers are used again to create the edges. Here, an edge is drawn from the category of the sending method to the category of the sent message. Multiple edges are merged into one with edge weight. The **size** of the nodes is calculated using the number of incoming and outgoing edges. The **distance** of nodes is calculated by the general repulsion of nodes and the attracting force of edges.

**Example**:

<img src="https://user-images.githubusercontent.com/40767277/184426756-810ddec4-d400-4a6b-811d-5c382a08a9ba.png" height=400px>

The example is taken from the scenario [Opening a Morph in the World](Opening-a-Morph-in-the-World).