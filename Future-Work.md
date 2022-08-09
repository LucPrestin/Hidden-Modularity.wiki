## Integrate Knowledge Into Squeak

The [workflow](Workflow#crossed-system-boundaries) currently has the issue that the gained insights remain here, in the wiki, and do not benefit squeak or its users directly. 

## Pull the Visualization Into Squeak

As mentioned on the [workflow page](Workflow#crossed-system-boundaries), we have some system borders that we have to cross during the workflow. Especially the border between squeak, where we trace dynamic behavior and d3, where we display the data has major drawbacks:

1. It lengthens the feedback loop
2. It disconnects the visualization from the data it is based on

The first one is mainly an inconvenience. Sure it makes it harder to work on it, but in the end we can deal with it. The second one is where we actually get into problems. When creating the graphs we need to aggregate on some level. The nature of aggregation is that we actively remove detailed data. However, this data is useful when we want to look at a sub-structure in the large graph. Yet, it is simply no longer present in the visualization. 

Bringing the visualization back to squeak would allow us to store for each aggregation what data it is based on and thus still have the objects at hand, even though it looks like they are aggregated away. The objects could then be further explored by utilizing the full power of squeak as a live programming system.

## Use Different Insight Gaining Methods on Dynamic Behavior

During this project we focused on the communication structure within a trace. We could also use some different approaches to get further insights out of the dynamic behavior. Ideas include:

### Statistical Approaches

**Trace Size**



**Interface usage**

- statistical approaches
  - $| \text{used object's interface} | \over | \text{object's interface} |$



### Utilizing the Chronology

  - currently we look at the communication only as a whole. It might be interesting to have a look at certain time slices ([#39](https://github.com/LucPrestin/Hidden-Modularity/issues/39))

## Use Different (Semi- or structured) Data

