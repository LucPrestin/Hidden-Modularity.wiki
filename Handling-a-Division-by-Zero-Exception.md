## Description

Handling exceptions is an essential part of robust programming. At the same time, throwing and catching exceptions is a complex part of the system. To reduce as much complexity as possible, in order to still be able to keep track of the whole, the handling of a division by zero is a good starting point.

## Code

```smalltalk
^ TDBCursor traceForBlock: [
    [2 / 0] on: ZeroDivide do: [:ex | ex resume: 0]
]
```

## Hypotheses

- Das Handling von Division durch null ist recht stark eingegrenzt in den Kontext von Zahlen. Entsprechend erwarten wir wenig beteiligte Klassen. Vor allem die Exception selbst, den Methoden Context, der zur Nachverfolgung verwendet werden dürfte und die Zahlen selbst
- `on:do:` setzt einen Marker auf dem Stack, um zu wissen, ob eine Exception schon abgehandelt wurde. Das sollte im Trace auch erkennbar sein.

## Evaluation

| ![image](https://user-images.githubusercontent.com/40767277/184553078-8ec84058-347f-4cd3-aa4b-e63b65c84afe.png) | ![image](https://user-images.githubusercontent.com/40767277/184553093-b8f6c1ed-c9f7-4b81-b94a-e5daca901533.png) |
| :---: | :---: |
| Knotengröße auf Basis der eingehenden und ausgehenden Kanten | Knotengröße zusätzlich unter Betrachtung der Kantengewichte |

### Hypothese 1: beteiligte Klassen

Im Groben scheint die Hypothese gestimmt zu haben. Es handelt sich um ein wenige beteiligte Klassen, wobei die größten zum Kontrollfluss der Exception gehören oder Zahlen sind. Unerwartet ist das `UndefinedObject` hier. 

### Hypothese 2: Stack Marker

Hier ist keine sinnvolle Aussage aufgrund des Communicator Graph traffbar. Es gibt zumindest keine Explizite Klasse, die den Zugriff zum Stack kapselt. Einen detaillierteren Eindruck dafür könnte man über den [Communicator Method Category Graph]() bekommen:

| ![image](https://user-images.githubusercontent.com/40767277/184553078-8ec84058-347f-4cd3-aa4b-e63b65c84afe.png) | ![image](https://user-images.githubusercontent.com/40767277/184553291-903c07f7-4002-4284-8c7c-0467b9d0519b.png) |
|:---:|:---:|
|Communicator Graph|Communicator Method Category Graph|

Hier gibt es unter Anderem die Kategorie `Context: private-exceptions`. Wenn wir uns dort einmal in Squeak umschauen, finden wir die Methode `Context>>handleSignal:` mit folgendem Inhalt:

```smalltalk
handleSignal: exception
	"Sent to handler (on:do:) contexts only.
	Execute the handler action block"

	| val |
	<primitive: 199>  "just a marker, fail and execute the following"
	exception privHandlerContext: self contextTag.
	self deactivateHandler. "Prevent re-entering the action block, unless it is explicitely rearmed"
	val := [self fireHandlerActionForSignal: exception] ensure: [self reactivateHandler].
	self return: val  "return from self if not otherwise directed in handle block"
```

Hier kommen die Teile zusammen. Zum Einen deutet der Methodenkommentar darauf hin, dass es sich speziell um eine Methode für `on:do:` handelt, was das ist, wonach wir gesucht haben. Der nächste Kommentar markiert dann eine Primitive, die einen Marker setzt. Hier könnte es sich um den gesuchten Marker handeln.

Auch wenn wir den Marker nicht direkt sehen konnten, hat uns der Communicator Method Category Graph dennoch auf die richtige Spur gebracht.

## Further insights (optionally)
