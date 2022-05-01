As said in the research goal, we aim to explore and document the main features of squeak, namely:

- User Input
- Graphics Output
- Network Access

This page documents entry points for each of these features.

## User Input

Users can make different inputs in Squeak/Smalltalk based on which tool they are using. Most of it boils down to handling keyboard or mouse events. Therefore, the following ideas resolve around that

### Keyboard Events

Keyboard events can be used for a variety of use cases. Most of the time, users will use the keyboard to type some form of text. The second use case is that of using keyboard shortcuts.

#### Text

Be it code, plain text or markdown documentations, typing characters is the main use case of a keyboard. To trace this, a modified `PluggableTextMorphPlus` could be used that executes its unmodified code, but traces it and opens a trace debugger afterwards. This `TracedPluggableTextMorphPlus` could then be applied to tools like the Workspace.

#### Keyboard shortcuts

Keyboard shortcuts can be assigned either to the world or a specific tool. Using `CTRL+B` in the world for example opens a system browser. This shortcut could be altered to still do that, but trace the process behind it.

## Graphics Output

For a simple example, a Morph could be created that overrides the `drawOn:` method to trace its execution. This must be done carefully, as it gets called frequently and thus may open lots and lots of trace debuggers while trying to look at the data.

## Network Access

tbd (I currently don't have the knowledge to do network accesses)