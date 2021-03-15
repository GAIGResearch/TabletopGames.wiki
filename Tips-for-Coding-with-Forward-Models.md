When implementing a game designed with a Forward Model the most important mindset to get into is that everything needs to be designed from the perspective of deep copies. 
When an agent is planning it will take a copy of the current state, apply several actions, possibly then save a 'snapshot' at a point to go revert back to, and then apply several more actions. It is critical that when a copy if taken of an Object (be it of a Game State, a Card, a TurnOrder, or anything else) there is absolutely no chance that changes to the copied Object can impact the original Object, or vice versa.

This is a very common source of often very subtle bugs in a game implementation. Avoiding opportunities for these bugs is helped by a style of programming that tends to the more 'functional'.

## Avoid Object References
If an Object is to be safely copied, then avoiding any direct references to other non-primitive Objects is vital. Consider the setup:

  * Object A references Object B and Object C
  * Object D references Object C

When calling `A.copy()`, we also need to copy B and C to avoid any changes to these affecting the original A. But when we copy Object D
 
## Seek Immutability  
This is an exception to the point above. If an Object is immutable (i.e. once instantiated it cannot change state, and has no externally available methods that permit this) then we do not need to copy it, and `copy()` can simply return `this`.
In the example above, if Object C were immutable, 

As a further advantage, copying a state with lots of immutable components is very quick!

There is a downside to this however, and a reason that we do not go the whole functional hog and make `GameState` immutable. This is entirely plausible, but means that when we apply any `AbstractAction` that results in a change, we have to generate a whole new `GameState` as the successor state, leaving the old one unchanged. Generally speaking this is a bad idea as the performance hit of generating a new `GameState` is orders of magnitude larger than making a small change to internal mutable state. 

As an illustration of this, have a look at the relative performance figures for the `next()` and `copy()` functions of various games on the [Performance](../Performance.md) page.

## Hashcode may be your friend