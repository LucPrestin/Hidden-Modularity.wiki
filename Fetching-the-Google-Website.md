## Scenario description

One of the main features of Squeak are its capabilities to access network resource. Part of it is the `WebClient` class. It offers an interface to make different http request to web resources. We chose to trace an http get request in its construction, postulation and result parsing.

## Approach

1. Trace a http get request
2. Use the HMTraceParser to extract message graphs
   - Extract the communication graph on class granularity to get a sense for participating classes
   - Extract the communication method category graph to get a sense for which interfaces of which classes is used in the communication
   - Extract the method category graph to get a sense for which interfaces are used 
3. Visualize all graphs with a force simulation
4. Try to verify and falsify the hypothesis based on the graphs
5. See what other insights we can get

## Hypothesis

- The WebClient plays a comparatively small role, as it only needs to create a request object and send it
- The WebRequest is the central part of this trace. It should encapsulate the request generation, result parsing and so on
- String parsing should be a big cluster as well

## Experiment

**Code to trace**:

```SmallTalk
(WebClient httpGet: 'https://google.com') content
```

## Results

### Graphs

#### Communication Graphs

**node size equal for all nodes**:

![image](https://user-images.githubusercontent.com/40767277/176166031-ce9a0355-454c-4f61-80b5-685b2bf1fd1a.png)

**node size calculated by amount of incoming edges**:

![image](https://user-images.githubusercontent.com/40767277/176166774-532bef3f-54bb-4d7f-a99a-aae620d1a9f5.png)

**node size calculated by amount of outgoing edges**:

![image](https://user-images.githubusercontent.com/40767277/176167728-0238dd40-f7a0-46e3-83b0-0f1ebbd56f43.png)

**node size calculated by amount of incoming and outgoing edges**:

![image](https://user-images.githubusercontent.com/40767277/176168564-e7ed3ca5-7d73-49c5-9f62-a804e0b4bb08.png)

### Hypothesis 1: The WebClient plays a small role

### Hypothesis 2: The WebRequest is the central part

### Hypothesis 3: String parsing is a big cluster

From the communication graph:

![image](https://user-images.githubusercontent.com/40767277/176166207-1928d4be-3cd8-4699-a1fa-7e3841550b1f.png)

Many different Text converters are part of the communication. But as this graph only shows, what classes are part of the communication. It does not show, how much they actually communicate. For this, we can use a graph that calculates the node sizes by incoming, outgoing, or both kind of edges. Firstly, incoming messages:

![image](https://user-images.githubusercontent.com/40767277/176167471-6488de29-2380-4357-abe7-6b1f01e50c6a.png)

We can see, that most text converter subclasses stay at the same size. Only the super class `TextConverter`, the `UTF8TextConverter`, and the `ISO88591TextConverter` are drawn larger, which suggests that only those two actually play some role in the scenario. However, these are only the messages sent to these classes and their objects. It does not necessarily mean, that they provide much for the scenario. Therefore it makes sense to have a look at node sizes by outgoing edges.

![image](https://user-images.githubusercontent.com/40767277/176167792-ab611802-083e-4ffd-8ea0-383d0b69e6c9.png)

It looks very similar to the graph with node sizes by incoming edges. This suggests, that also only these classes actively participate in the scenario, all other TextConverter subclasses seem to not be used really. 

When looking at the code, this is also what we can see there. When building the content string, the WebResponse asks the TextConverter class for a new converter specialized for its encoding. The TextConverter class object then iterates over all its subclasses to ask them whether they can handle that encoding. The first one that answers that it can is then used for the actual conversion. This can also be seen when drawing the edges of the graph. This time, all edges are taken into account for the node size calculation.

![image](https://user-images.githubusercontent.com/40767277/176170672-79fda99e-5865-4632-b558-4638e7d0d078.png)

The converters that are actually used thus seem to be the `UTF8TextConverter` and the `ISO88591TextConverter`. To check on that, we can also adjust the node sizes for the edge weights. The edge weights translate to how often a message was sent between these two classes. When doing that, we get this image:

![image](https://user-images.githubusercontent.com/40767277/176173179-d10146b4-90b8-43e5-882a-770faf8457dd.png)

The cluster of `TextConverters` are so small, that the cannot be seen on this zoom level. The big blue node is the `ISO88591TextConverter`. The `UTF8TextConverter` is also so small that it cannot be seen.

![image](https://user-images.githubusercontent.com/40767277/176173465-3f2e0409-d432-4d0c-be4b-4e2f1768a59c.png)

Thus, we conclude that of the text converters, only the `ISO88591TextConverter` is used and that to a substancial part.

## Conclusion