The [Workflow](Workflow) we are currently using does not have to serve the sole purpose of finding out about a feature of squeak. It can also be used to gain insight into dynamic behavior when programming ones own software. For this, however, the workflow has to be adapted. As strongly manual as it is now, it is not usefully in daily work. Ideas how this can be achieved are documented on this page.

## Improvement of other tools

The data extracted with the `HMTraceParser` are also interesting for other tools, because they can form a good heuristic depending on the application. Here we refer to the [future work page](Future-Work#integrate-knowledge-into-squeak).

## Integration into the ecosystem

In Squeak, a tool never stands alone. It must seamlessly integrate into the existing ecosystem. Here is a schematic of how that can happen:

<img src="https://user-images.githubusercontent.com/40767277/184212348-d6bec544-7b2c-479b-80ae-db5a4323a405.jpg" height=500px>

Data sources for the tool would be the usual do-its, tests, etc. For this, we would create a new menu item along with a shortcut. (e.g. `trace it (t)`). 

<img src="https://user-images.githubusercontent.com/40767277/184215814-3ad4ec5c-f5af-46f5-88db-9eae05a0da6d.jpg" height=500px>
<img src="https://user-images.githubusercontent.com/40767277/184215453-bd70c796-eeb0-4985-81cc-6e269b25d173.jpg" height=500px>
<img src="https://user-images.githubusercontent.com/40767277/184215542-185d0379-3962-4509-8fc9-0389e23da01a.jpg" height=500px>

As soon as code is executed with this shortcut, the execution is traced in the background using the TraceDebugger. The trace then gets loaded into the tool together with the traced code snippet. 

Inside the tool one could then interact with the code and its elements as usual, e.g. by using shortcuts. In addition, the code would be editable and the new version could be executed and traced again. The updated data would then be displayed by the tool again.

## Tool

The tool itself has four things it must be able to do.

1. Display all the needed information
  - The code snipped used as input and where it came from
  - Statistics calculated based on the trace (see [future work](Future-Work#statistical-approaches))
  - The visualizations, now pulled into squeak (see [future work](Future-Work#pull-the-visualization-into-squeak))
2. Allow for adaptations of the code and a refreshed fresh trace
3. Interact with the code as usual
  - inspect objects
  - browse objects
  - execute normally
  - ...
4. Allow to display multiple visualizations next to each other in order to compare multiple views of the same data

### Overview

As a first design, the tool could look like this:

<img src="https://user-images.githubusercontent.com/40767277/184218167-d3ea33fe-6b02-4b8d-bcb2-f65e0660cfc0.jpg" height=500px>

It consists of three main parts.

1. A code pane
2. A container for the calculated statistics
3. A container for the visualizations

### Code Pane

The code pane consists of three main parts. At the top, there is the information about the code's origin. Here, it came from a Workspace. For a TestCase, the test case would be displayed here. Do-its from a System browser would be displayed accordingly. 

Below that, we have the code itself. It would sit in a `PluggableTextMorphPlus` that ects as a code mirror, with the usual interaction techniques. This, of course, includes tracing only parts of the code too.

<img src="https://user-images.githubusercontent.com/40767277/184219626-c5589201-47b2-4b29-b421-38119441fb2e.jpg" height=500px>
<img src="https://user-images.githubusercontent.com/40767277/184219710-35615d99-70e9-48d9-ad27-4e46a0fb89d3.jpg" height=500px>

The third part is the button that allows for re-tracing the whole code insight the code pane.

### Statistics Container

The statistics container does exactly what it is named after. It displays the statistics for the current trace. For which statistics that could be, have a look at the [future work page](Future-Work#statistical-approaches).

### Visualization Container

The visualization container can normally display exactly one visualization. Which one can be selected via a drop-down menu.

In the visualization, all interactions that are possible so far would be supported: moving around in the canvas by dragging, zooming, etc. Additionally, it would also be possible to click on a node, as noted in the the [related spike](spikes#force-simulation-in-squeak), to inspect the data behind it.

<img src="https://user-images.githubusercontent.com/40767277/184222185-79132785-34f2-4962-a108-ec8d35f31375.jpg" height=500px>

To still get multiple views of the data, a new visualization window could be opened as a pop-out:

<img src="https://user-images.githubusercontent.com/40767277/184222380-c2a72db8-01b5-4fbc-a7d0-42af46086059.jpg" height=500px>
