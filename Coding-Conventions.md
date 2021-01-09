
# Performance
We want games to run fast. This is true whether using statistical forward planning techniques such as MCTS, or Reinforcement Learning (once we get around to implementing a clear interface for this). The ForwardModel.next() and GameState.copy() methods are called multiple times, and should not be too slow. However, the usual software engineering adage of write a good solution first, and only optimise for performance when you have a problem, still holds.

To quote Donald Knuth
> We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil.

As a guide to times for the next and copy methods, compare the games outlined below (an exhaustive list as of January 2021):

|Game|Copy (ms)|Next(ms)|
|---|---|---|
| | |

These are example stats from a rather old desktop computer, but give rough order of magnitude. They are averages calculated with Random agent play using GameReport. Only bother optimising if your game differs significantly from these examples; and it will obviously always be dependent on the game complexity and number of mutable components that need to be copied/updated.

## Using lambdas, method references and streams
One point of contention has been the relative performance of lambdas, method references and streams in code.

[impact of closures in lambdas and method references](https://medium.com/@damian.kolasa/performance-implications-of-lambdas-and-method-references-when-mapping-a-stream-in-java-79f6e2da6806)
[method ref or labda in a loop is bad mkay](https://ionutbalosin.com/2018/12/passing-thismethod-reference-within-a-loop-affects-performance/)

Out of curiosity we ran some rough-and-ready benchmark tests to see how much we should care.

```java
    double useMethodReference(List<Number> input) {
        return input.stream().mapToDouble(Number::doubleValue).sum();
    }

    double useLambda(List<Number> input) {
        return input.stream().mapToDouble(i -> i.doubleValue()).sum();
    }

    double useUglyJava(List<Number> input) {
        double retValue = 0.0;
        for (Number n : input) {
            retValue += n.doubleValue();
        }
        return retValue;
    }
```
