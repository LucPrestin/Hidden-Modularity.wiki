The [Workflow](Workflow) we are currently using does not have to serve the sole purpose of finding out about a feature of squeak. It can also be used to gain insight into dynamic behavior when programming ones own software. For this, however, the workflow has to be adapted. As strongly manual as it is now, it is not usefully in daily work. Ideas how this can be achieved are documented on this page.

## Improvement of other tools

The data extracted with the `HMTraceParser` are also interesting for other tools, because they can form a good heuristic depending on the application. Here we refer to the [Future Work page](Future-Work#integrate-knowledge-into-squeak).

## Integration into the ecosystem

In Squeak, a tool never stands alone. It must seamlessly integrate into the existing ecosystem. Here is a schematic of how that can happen:

<img src="https://user-images.githubusercontent.com/40767277/184212348-d6bec544-7b2c-479b-80ae-db5a4323a405.jpg" height=500px>

Data sources for the tool would be the usual do-its, tests, etc. For this, we would create a new menu item along with a shortcut. (e.g. `trace it (t)`). 

As soon as code is executed with this shortcut, the execution is traced in the background using the TraceDebugger. The trace then gets loaded into the tool together with the traced code snippet. 

Inside the tool one could then interact with the code and its elements as usual, e.g. by using shortcuts. In addition, the code would be editable and the new version could be executed and traced again. The updated data would then be displayed by the tool again. 