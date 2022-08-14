## Description



## Code

```smalltalk
^ TDBCursor traceForBlock: [Morph new openInWorld]
```

## Hypotheses



## Evaluation



## Further insights (optionally)

---

TODO: update

## `Morph>>drawOn:`

**Idea**:

Here we wanted to see who is actually involved when a morph redraws. 

**Hypothesis**:

We did not hypothesize anything in advance of this investigation. It was originally intended to be a "just a peek". This is definitely a missed opportunity and will be addressed in future investigations.

**Approach**:

1. We created the [HMTracedMorph](https://github.com/LucPrestin/Hidden-Modularity/tree/main/packages/HiddenModularity.package/HMTracedMorph.class), a morph subclass that overrides `Morph>>drawOn:` and executes `[super drawOn: aCanvas] traceAndDebug` in it.
2. We opened the model explorer on the TraceDebugger to inspect the underlying data.
3. In the explorer we selected the TDBCursor to be attached to `self` to execute to following code and print its result: `(HMTraceParser new messageGraphFrom: self) asJsonString`. This returns a graph with directed, weighted edges, where the direction indicates which context called which method. The weight reflects how many times that call occurred throughout the trace.
4. We then copied that JSON string into a JavaScript Object to use it with a d3-force simulation, hoping this would reveal communication clusters

**Results**:

The forces simulation can be seen on the [github pages entry](https://lucprestin.github.io/Hidden-Modularity/messageGraph.html). Please note that the canvas allows dragging it around with the mouse and zooming with the mouse wheel. If some label is not readable, a click on the corresponding circle prints it into the debugger console.

Screenshot of the resulting graph:

![image](https://user-images.githubusercontent.com/40767277/167264579-999b96d7-c74c-4738-95b7-d00e3b2e9624.png)

Six clusters can be identified here. At the very bottom left there are calls, which are mainly related to the style: 

![image](https://user-images.githubusercontent.com/40767277/167264612-d8004e7c-b45e-433c-865b-ea07a580e695.png)

The small cluster in the middle contains mainly point arithmetic:

![image](https://user-images.githubusercontent.com/40767277/167264647-6a0539cf-e83c-4aac-99ba-497758f37ff8.png)

The cluster to the left contains calculations concerning the underlying rectangle of the morph:

![image](https://user-images.githubusercontent.com/40767277/167264690-69837199-050f-47ea-aebc-9d9f4d80f2f2.png)

The other three clusters are closer together, making boundaries debatable.

![image](https://user-images.githubusercontent.com/40767277/167264776-d6a9bed1-4c8d-4277-8701-66e4f8ebe01a.png)

We propose the following partitioning:

![image](https://user-images.githubusercontent.com/40767277/167264790-05562a54-759c-4aac-a050-cdb470902af3.png)

In the lower cluster there is a lot of code that goes to the actual display. In the middle cluster is mainly code of the FormCanvas, but also some styling. The upper cluster contains the code that goes into Morphic. The red circles represent the HMTracedMorph. The others are also located near there. But here is also the code of the tracing included. The light blue and yellow circles represent the start of the trace and should be better excluded in future visualizations.
