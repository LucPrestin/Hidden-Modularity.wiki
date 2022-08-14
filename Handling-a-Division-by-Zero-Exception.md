## Description



## Code

```smalltalk
^ TDBCursor traceForBlock: [
    [2 / 0] on: ZeroDivide do: [:ex | ex resume: 0]
]
```

## Hypotheses



## Evaluation



## Further insights (optionally)
