## Description



## Code

```smalltalk
| browser window cursor |
	
browser := SystemBrowser defaultOpenBrowser.
window := browser containingWindow.

window submorphsDo: [:submorph | submorph layoutChanged].

^ TDBCursor traceForBlock: [window fullBounds].

```

## Hypotheses



## Evaluation



## Further insights (optionally)
