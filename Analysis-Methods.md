## Workflow

## Graphs and Visualizing Them

As described in the workflow, we extract a series of communication-based graphs to visualize the traces. The difference between the graphs is how the mapping between the traces and the graph parameters was designed. The `HMTraceParser` allows for swapping the calculation method of all visualization parameters. This way a new type of graph can be easily added to the existing ones.

At the **trace level**, we have the following data points:

- Participant properties
  - Object identity
  - The class of an object
  - The package in which the class of the object is located
- Communication properties
  - The message
  - Who the sender is
  - Who the receiver is
- Chronology

At the **visualization level** we have the following parameters:

![image](https://user-images.githubusercontent.com/40767277/184366764-c3c84a8c-98ed-43ec-8930-7fe09152eaf4.png)

There are currently three different graphs implemented with three different mappings between them:
- [Communicator Graphs](Communicator-Graph)
- [Communicator Method Category Graphs](Communicator-Method-Category-Graph)
- [Method Category Graphs](Method-Category-Graph)

In general, for all graphs, if aggregation would cause there to be $n$ edges between two nodes, they are merged into one edge with edge weight $n$.