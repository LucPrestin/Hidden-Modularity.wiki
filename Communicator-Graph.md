Der Communicator Graph benutzt das folgende Mapping zwischen den Daten des Traces und den visuellen Parametern:

<img src="https://user-images.githubusercontent.com/40767277/184371064-3a83c8d8-1a34-4b31-b933-8c3c65ca5832.png" height=300px>

Die kommunizierenden Objekte werden ihrer Klasse zugeordnet. Für jede Klasse wird ein Knoten mit entsprechendem **Label** erstellt. Über die **Farbe** wird die Zugehörigkeit der Klasse der kommunizierenden Objekte zu einem Package dargestellt. 

Die Sender und Receiver werden genutzt, um die Kanten zwischen den Knoten zu berechnen. Das wirkt sich dann indirekt auf die Größe und Entfernung der Knoten aus. Die **Größe** der Knoten wird über die Anzahl der ein- und ausgehenden Kanten berechnet. Die **Distanz** auf Basis der Kantengewichte. Grundsätzlich stoßen sich alle Knoten ab. Diejenigen Knoten mit einer Kante dazwischen werden jedoch mit einer Kraft in höhe des Kantengewichts aneinandergezogen.

**Beispiel**:

<img src="https://user-images.githubusercontent.com/40767277/184377518-67884bda-b076-4efe-bb68-22e21f4a7a6f.png" height=400px>

Das Beispiel ist dem Szenario [Opening a Morph in the World](Opening-a-Morph-in-the-World) entnommen. Beteiligt sind u.A. der Morph selbst, zugeordnet dem Morph-Knoten, sowie Objekte der Rectangle-Klasse, die wiederum Punkte benutzen, den entsprechenden Klassen zugeordnet. 

`Morph`, `MorphExtension`, `BorderStyle` usw. haben die gleiche Farbe, weil sie alle dem `Morphc` package angehören. Genauso sind `Rectangle` und `Point` aus dem gleichen package: `Graphics`.

Dabei gehen die meisten Nachrichten von Objekten der `Rectangle` Klasse aus, bzw. werden zu ihnen geschickt. Erkennbar daran, dass es der größte Knoten ist.

Bei der Interpretation der Distanz muss man etwas vorsichtig sein. Nur weil zwei Knoten nebeneinander sind, heißt es nicht, dass es auch Nachrichten dazwischen gab. Umgekehrt heißt eine weite Entferunung auch nicht unbedingt, dass es meine Nachricht gab. Gerade bei kleinen oder stark verknüpften Graphen kann es passieren, dass das Layouting das nicht immer für alle Knoten beachten kann. Das ist erkennbar, wenn wir uns von dem Beispiel einmal die Kanten einzeichnen lassen:

<img src="https://user-images.githubusercontent.com/40767277/184379988-32ac4fd1-5c7b-4415-9854-75896f0c3134.png" height=400px>

`Color` ist beispielsweise direkt neben `Error` und `ExceptionSet` angesiedelt, hat aber keine Kante dorthin. Die Einzige Verbindung ist zum Morph. `PasteUpMorph` und `Morph` sind recht weit voneinander entfernt, haben jedoch eine direkte Kante zueinander.

Dennoch kann und dieser Graph helfen, Cluster von zusammenarbeitenden Klassen zu erkennen. Ein Beispiel hier wäre das Szenario [Fetching the Google Website](Fetching-the-Google-Website).
