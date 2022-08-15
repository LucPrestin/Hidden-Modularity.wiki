## Description

Dieses Szenario is quasi die Umkehrung des [Öffnens eines `SystemBrowsers`](Opening-a-System-Browser-via-Workspace). Wir wollen ihn nun nach der "Benutzung" mittels eines Mausklicks schließen. 

Dafür erstellen wir erst einen `SystemBrowser`, um dann den Schließen-Button im Fenster zu holen. Auf diesem simulieren wir dann ein Click-Event, indem wir hintereinander die Events `redMouseDownAt:` und `redMouseUpAt:` senden.

## Code

```smalltalk

| browser button hand |

hand := HandMorph new.
browser := SystemBrowser defaultOpenBrowser.
button := browser containingWindow labelArea submorphs first.
	
^ TDBCursor traceForBlock: [
    button handleEvent: ((UserInputEventTests new redMouseDownAt: button center) setHand: hand).
    button handleEvent: ((UserInputEventTests new redMouseUpAt: button center) setHand: hand)
]

```

## Hypotheses



## Evaluation



## Further insights (optionally)
