## Force Simulation in Squeak

### Question of the spike

As described in issue [#36](https://github.com/LucPrestin/Hidden-Modularity/issues/36), the current [workflow](Workflow) is not yet optimal due to system boundaries that we encounter. Specifically, we have two issues that should be addressed:

1. the feedback loop is longer than usual in a live-programming system, too long.
2. because we load d3-force over a CDN we are dependent on an internet connection
3. when creating and exporting the graph, the way back from the graph to the base data is lost

So the question is, can we port the visualization to Squeak while remodeling the graph construction so that we still have a path back to the base data?

### Approach

Currently we use [d3-force](https://github.com/d3/d3-force) for the layouting and visualization of the graph. The source code is open source and licensed under ISC License. So we could reimplement the code in Smalltalk.

The simulation would work with the reimplemented source code, the visualization would work with Morphic, because we only have to draw some circles, texts and lines.

For the way back to the data, we could replace the `idExtractionBlock` when parsing the trace so that we create an object for each extracted id that holds a reference to all objects that got that id. The graph node would then be based on that created object and thus allow us to access the base data of each node. 

### Evaluation

Creating and including the intermediary object presents no difficulty. 

Drawing the graph using Morphic is also straight-forward. 

The simulation, on the other hand, is more complicated. The simulation code is relatively clear, but uses a quad-tree for its layout, which does not exist in Squeak yet. Accordingly, this data structure would have to be implemented first for the d3-force implementation to be a manual translation from JavaScript to Smalltalk.

### Conclusion

At the time we evaluated this spike, we were primarily concerned with problems 1 and 2. The visualization is a tool that gave us interesting results even as it is. The use case to go back to the base data came later.

Since it was more of a convenience and availability issue for us, but it worked well enough for now, the conclusion was that implementing a quad tree would take too much time away. Implementing an own layout system and adapting the d3-code to it would also be time consuming. We could also put that time into improving the HMTraceParser or finding new and evaluating existing scenarios.

The issue was put on hold for the time being.

## Tracing an Image Startup



### Approach



### Evaluation



### Conclusion

