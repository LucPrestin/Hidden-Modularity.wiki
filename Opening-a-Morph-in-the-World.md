## Description

Morphs sind die Bausteine, auf denen der graphische Output von Squeak basiert. Da das ein feature ist, das wir untersuchen wollen, bietet es sich an, mit dem einfachsten Beispiel zu starten: dem Öffnen eines simplen Morphs in der Welt

## Code

```smalltalk
^ TDBCursor traceForBlock: [Morph new openInWorld]
```

## Hypotheses

- drawing a simple morph should be a simple thing with few participating classes. We'd expect to see a rather small graph.
- We would expect to see things related to point arithmetic, the morph itself, and classes related to graphics routines, like colors.

## Evaluation

![image](https://user-images.githubusercontent.com/40767277/184575952-81cec1db-8852-4fb5-9e3f-acd53c882aaf.png)

## Further insights (optionally)

Screenshots from older versions of the graph, on a more fine-grained data basis (colors don't match, as we changed the color calculation mid-project):

| |
|:---:|
|![image](https://user-images.githubusercontent.com/40767277/167264579-999b96d7-c74c-4738-95b7-d00e3b2e9624.png)|
|![image](https://user-images.githubusercontent.com/40767277/167264612-d8004e7c-b45e-433c-865b-ea07a580e695.png)|
|![image](https://user-images.githubusercontent.com/40767277/167264647-6a0539cf-e83c-4aac-99ba-497758f37ff8.png)|
|![image](https://user-images.githubusercontent.com/40767277/167264690-69837199-050f-47ea-aebc-9d9f4d80f2f2.png)|
|![image](https://user-images.githubusercontent.com/40767277/167264776-d6a9bed1-4c8d-4277-8701-66e4f8ebe01a.png)|
|![image](https://user-images.githubusercontent.com/40767277/167264790-05562a54-759c-4aac-a050-cdb470902af3.png)|
