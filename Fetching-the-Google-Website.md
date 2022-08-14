## Description

One of the main features of Squeak are its capabilities to access network resource. Part of it is the `WebClient` class. It offers an interface to make different http request to web resources. We chose to trace an http get request in its construction, postulation and result parsing. Here we have examined two different manifestations. On the one hand, we simply make the request and receive the response. On the other hand, we also access the content of the response.

---

## Fetching With Content Access

### Code

```SmallTalk
(WebClient httpGet: 'https://google.com') content
```

### Hypotheses

1. The WebClient plays a comparatively small role, as it only needs to create a request object and send it
2. The WebRequest is the central part of this trace. It should encapsulate the request generation, result parsing and so on
3. String parsing should be a big cluster as well

### Evaluation


### Graphs

#### Communication Graphs

| ![image](https://user-images.githubusercontent.com/40767277/184551563-61fe4213-1fa8-466a-a8c3-c41dd7b363a8.png) | ![image](https://user-images.githubusercontent.com/40767277/184551583-ac91bf62-f155-41b6-b46a-4693365126ab.png)|
|:---:|:---:|
| node size equal for all nodes  | node size calculated by amount of incoming and outgoing edges |
| ![image](https://user-images.githubusercontent.com/40767277/184551718-31ae0364-c976-412b-a5f4-427ac1d050c2.png) |![image](https://user-images.githubusercontent.com/40767277/184551686-6d26c9da-f072-433b-bdb6-eecb315cd70e.png)|
| node size calculated by amount of incoming edges  | node size calculated by amount of outgoing edges  |

### Hypothesis 1: The WebClient plays a small role

For this, we can have a look at the graph with node sized adjusted by the amount of incoming and outgoing edges. 

| ![image](https://user-images.githubusercontent.com/40767277/184551747-aa3c2e03-11c1-461b-ac5c-e3c2520910f2.png) | ![image](https://user-images.githubusercontent.com/40767277/184551805-e98db218-e636-46f9-be7b-0b3c8266c236.png) | ![image](https://user-images.githubusercontent.com/40767277/184551890-4859fdc9-206b-46bf-b133-3a463586a8ff.png) |
|:---:|:---:|:---:|
| Incoming Edges | Outgoing Edges | Incoming and Outgoing Edges |

Interestingly, the WebClient seems to be as big as the WebResponse and bigger than the WebRequest. The way that these sizes are calculated suggests, that there were more method calls from and to the WebClient than the WebRequest. This indicates that the WebClient is in fact quite important and the Hypothesis is false.

### Hypothesis 2: The WebRequest is the central part

For this, we can haave a look at the graph with node sized adjusted by the amount of incoming and outgoing edges.

| ![image](https://user-images.githubusercontent.com/40767277/184551747-aa3c2e03-11c1-461b-ac5c-e3c2520910f2.png) | ![image](https://user-images.githubusercontent.com/40767277/184551805-e98db218-e636-46f9-be7b-0b3c8266c236.png) | ![image](https://user-images.githubusercontent.com/40767277/184551890-4859fdc9-206b-46bf-b133-3a463586a8ff.png) |
|:---:|:---:|:---:|
| Incoming Edges | Outgoing Edges | Incoming and Outgoing Edges |

Interestingly, the WebRequest is comparatively small in each of these graphs. This suggests that it actually does less than the WebClient or WebResponse.

An explanation for why the WebRequest is smaller than the WebResponse is that the Trace is not only about the request, but also the result parsing. A new trace without the result parsing should be made.

### Hypothesis 3: String parsing is a big cluster

From the general graph above, we can see that many different Text converters are part of the communication. But it does not show, how much they actually communicate. For this, we can use a graph that calculates the node sizes by incoming, outgoing, or both kind of edges.

| ![image](https://user-images.githubusercontent.com/40767277/184551777-ebe5ebbf-f843-4f56-8939-9ed3386a1786.png)  | ![image](https://user-images.githubusercontent.com/40767277/184551940-41776227-a699-4f97-925b-4db8dd12fd5e.png) | ![image](https://user-images.githubusercontent.com/40767277/184551924-cb439c41-c22b-438d-816a-1dfdcb1bb28d.png)  |
|:---:|:---:|:---:|
| Incoming Edges  |  Outgoing Edges | Incoming and Outgoing Edges  |

We can see, that most text converter subclasses stay at the same size. Only the super class `TextConverter`, the `UTF8TextConverter`, and the `ISO88591TextConverter` are drawn larger, which suggests that only those actually play some role in the scenario. As the incoming and outgoing edges based graphs look similar, it seems as if those three really are communicating and the rest not.

When looking at the code, this is also what we can see there. When building the content string, the WebResponse asks the TextConverter class for a new converter specialized for its encoding. The TextConverter class object then iterates over all its subclasses to ask them whether they can handle that encoding. The first one that answers that it can is then used for the actual conversion. This can also be seen when drawing the edges of the graph. This time, all edges are taken into account for the node size calculation.

The converters that are actually used thus seem to be the `UTF8TextConverter` and the `ISO88591TextConverter`. To check on that, we can also adjust the node sizes for the edge weights. When doing this, the image spreads more apart. The ISO88591TextConverter is arranged in the middle of the other classes, whereas the UTF8TextConverter hard to even be found.

Thus, we conclude that of the text converters, only the `ISO88591TextConverter` is used and that to a substancial part.


### Further insights (optionally)

---

## Fetching Without Content Access

### Code

```SmallTalk
(WebClient httpGet: 'https://google.com')
```

### Hypotheses

We assume that the response's body gets lazily parsed at access. Therefore Classes that to string parsing should be less relevant than in the other manifestation. The rest should be about the same.

### Evaluation

The layouted graph now looks like this (node size adjusted by incoming and outgoing edges):

![image](https://user-images.githubusercontent.com/40767277/184551962-2adf637f-3284-4e9d-b6f3-c74d453766a2.png)

The change in layout suggests that there actually is a difference between the two scenarios. But all the `TextConverter` classes are still here, probably because at least the header needs to be parsed anyways. Just from looking at the bubble sizes, we cannot say whether the `TextConverters` are used more or less. Here, a way to substract the two graphs and compare the difference would be handy. For an idea on how to achieve this, have a look at issue [#62](https://github.com/LucPrestin/Hidden-Modularity/issues/62).

### Further insights (optionally)