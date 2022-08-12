## Description



## Code



## Hypotheses



## Evaluation



## Further insights (optionally)

---

## With Content Access

## Without Content Access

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

1. The WebClient plays a comparatively small role, as it only needs to create a request object and send it
2. The WebRequest is the central part of this trace. It should encapsulate the request generation, result parsing and so on
3. String parsing should be a big cluster as well

## Experiment

**Code to trace**:

```SmallTalk
(WebClient httpGet: 'https://google.com') content
```

## Results

### Graphs

#### Communication Graphs

| ![image](https://user-images.githubusercontent.com/40767277/177262095-1fd58499-0832-40df-a9fd-5d61c0d7bfb4.png) | ![image](https://user-images.githubusercontent.com/40767277/177262353-46695466-0d3c-42b7-a27c-91ddb45c5535.png) |
|:---:|:---:|
| node size equal for all nodes  | node size calculated by amount of incoming and outgoing edges |
|  ![image](https://user-images.githubusercontent.com/40767277/177262188-83218ec6-d025-4074-a844-88e6bdd3cb7a.png) | ![image](https://user-images.githubusercontent.com/40767277/177262263-1847d017-c74b-4237-a359-4865ede9d1a8.png)  |
| node size calculated by amount of incoming edges  | node size calculated by amount of outgoing edges  |

### Hypothesis 1: The WebClient plays a small role

For this, we can have a look at the graph with node sized adjusted by the amount of incoming and outgoing edges. 

| ![image](https://user-images.githubusercontent.com/40767277/177266619-098b8725-2f36-4255-96b2-82694645e74e.png) | ![image](https://user-images.githubusercontent.com/40767277/177266747-91099dd7-abcc-43b6-aa05-3fc26c0fca62.png) | ![image](https://user-images.githubusercontent.com/40767277/177267268-c84913ba-3467-4110-bce1-3bd8903a4e73.png) |
|:---:|:---:|:---:|
| Incoming Edges | Outgoing Edges | Incoming and Outgoing Edges |

Interestingly, the WebClient seems to be as big as the WebResponse and bigger than the WebRequest. The way that these sizes are calculated suggests, that there were more method calls from and to the WebClient than the WebRequest. This indicates that the WebClient is in fact quite important and the Hypothesis is false.

### Hypothesis 2: The WebRequest is the central part

For this, we can haave a look at the graph with node sized adjusted by the amount of incoming and outgoing edges.

| ![image](https://user-images.githubusercontent.com/40767277/177266619-098b8725-2f36-4255-96b2-82694645e74e.png) | ![image](https://user-images.githubusercontent.com/40767277/177266747-91099dd7-abcc-43b6-aa05-3fc26c0fca62.png) | ![image](https://user-images.githubusercontent.com/40767277/177267268-c84913ba-3467-4110-bce1-3bd8903a4e73.png) |
|:---:|:---:|:---:|
| Incoming Edges | Outgoing Edges | Incoming and Outgoing Edges |

Interestingly, the WebRequest is comparatively small in each of these graphs. This suggests that it actually does less than the WebClient or WebResponse.

An explanation for why the WebRequest is smaller than the WebResponse is that the Trace is not only about the request, but also the result parsing. A new trace without the result parsing should be made.

### Hypothesis 3: String parsing is a big cluster

From the general graph above, we can see that many different Text converters are part of the communication. But it does not show, how much they actually communicate. For this, we can use a graph that calculates the node sizes by incoming, outgoing, or both kind of edges.

| ![image](https://user-images.githubusercontent.com/40767277/177262697-e4fe76d9-5590-4c8f-b3fc-5b7de46059d3.png)  | ![image](https://user-images.githubusercontent.com/40767277/177262805-00edf8a4-fa7a-49bb-911c-af80b1cc9a7e.png)  | ![image](https://user-images.githubusercontent.com/40767277/177262895-978ef353-7570-4cc9-bbd0-882ed88ca50f.png)  |
|:---:|:---:|:---:|
| Incoming Edges  |  Outgoing Edges | Incoming and Outgoing Edges  |

We can see, that most text converter subclasses stay at the same size. Only the super class `TextConverter`, the `UTF8TextConverter`, and the `ISO88591TextConverter` are drawn larger, which suggests that only those actually play some role in the scenario. As the incoming and outgoing edges based graphs look similar, it seems as if those three really are communicating and the rest not.

When looking at the code, this is also what we can see there. When building the content string, the WebResponse asks the TextConverter class for a new converter specialized for its encoding. The TextConverter class object then iterates over all its subclasses to ask them whether they can handle that encoding. The first one that answers that it can is then used for the actual conversion. This can also be seen when drawing the edges of the graph. This time, all edges are taken into account for the node size calculation.

The converters that are actually used thus seem to be the `UTF8TextConverter` and the `ISO88591TextConverter`. To check on that, we can also adjust the node sizes for the edge weights. When doing this, the image spreads more apart. The ISO88591TextConverter is arranged in the middle of the other classes, whereas the UTF8TextConverter hard to even be found.

Thus, we conclude that of the text converters, only the `ISO88591TextConverter` is used and that to a substancial part.

## Conclusion