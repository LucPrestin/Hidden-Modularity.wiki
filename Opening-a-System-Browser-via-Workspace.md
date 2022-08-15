## Description

One of the most important tools is the `SystemBrowser` as it is our window to the code base of squeak. It is also a complex nesting of several layers of morphs. Therefore it makes a good example for more complex drawing.

## Code

```smalltalk
^ TDBCursor traceForBlock: [SystemBrowser defaultOpenBrowser]
```

## Hypotheses

- Wir erwarten viele verschiedene Arten von Morphs zu erkennen. Darunter ListMorphs, Buttons und TextMorphs wie den integrierten code editor.

## Evaluation



## Further insights (optionally)
