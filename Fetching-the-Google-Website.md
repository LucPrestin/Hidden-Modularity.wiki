TODO: update

## Idea

From issue [#16](https://github.com/LucPrestin/Hidden-Modularity/issues/16): It would be interesting to see what happens on network access. A simple entry point would be 

## Traced Code

See [HMCodeSnippetStorage>>fetchingGoogle](https://github.com/LucPrestin/Hidden-Modularity/blob/main/packages/HiddenModularity.package/HMCodeSnippetStorage.class/class/fetchingGoogle.st):

```Smalltalk
WebClient httpGet: 'https://squeak.org'
```

## Hypothesis

The message graphs potentially has two clusters
1. Things that relate to the http protocol: handling requests, fetching the result, ...
2. String manipulation: creating the fetch url, parsing the results, ...

## Approach

1. Trace the code above
2. Use the HMTraceParser to extract message graphs
  - Extract the [message graph](https://github.com/LucPrestin/Hidden-Modularity/wiki/Message-Graphs)
  - Extract the [message category graph]()
  - For both, calculate the size of nodes by the amount of incoming edges
3. Visualize both graphs with a force simulation

## Results

### Message Graph

**Overview**:
![image](https://user-images.githubusercontent.com/40767277/174731539-9d6f74ae-3693-40b9-9289-eeb2a4b67e11.png)

**Some detailed looks**:

All TextConverter subclasses

![image](https://user-images.githubusercontent.com/40767277/174731805-1265275b-f6c8-42ff-b2b8-9f3bd6e8d375.png)

In yellow: Classes that belong to handling web requests

![image](https://user-images.githubusercontent.com/40767277/174732642-fce718f3-b7d8-4115-af10-b1ff7ff3779c.png)

### Message Category Graph

**Overview**:

![image](https://user-images.githubusercontent.com/40767277/174733505-eb7ee0b3-9772-43be-b86b-cceb36f607c3.png)

**Some detailed looks**:
