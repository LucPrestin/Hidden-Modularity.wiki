## `WebClient httpGet: 'https://squeak.org'`

**Idea**:

From issue [#16](https://github.com/LucPrestin/Hidden-Modularity/issues/16): 

It would be interesting to see what happens on network access. A simple entry point would be 

```Smalltalk
WebClient httpGet: 'https://squeak.org'
```

**Hypothesis**:

The message graphs potentially has two clusters
1. Things that relate to the http protocol: handling requests, fetching the result, ...
2. String manipulation: creating the fetch url, parsing the results, ...

**Approach**:

1. Execute the following snippet in a workspace: `[WebClient httpGet: 'https://squeak.org'] traceAndDebug`
2. Use the HMTraceParser to extract the message graph (have a look at the [approach for graphics output](https://github.com/LucPrestin/Hidden-Modularity/wiki/Graphics-Output) for detailed information)
3. Use the message graph with a d3-force simulation

**Results**:
