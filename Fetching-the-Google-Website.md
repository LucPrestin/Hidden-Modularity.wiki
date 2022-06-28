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

