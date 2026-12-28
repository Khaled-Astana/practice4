# OOP Practice 04: Stacks and Counters

**Student:** Khaled R. M. Elhobe (ID 263272), D = 2

## Task 1. Break it

**1.** `Main.java` pushes 1, 2 and 3, then calls `stack.set(0, 99)`.
`pop()` prints 3, 2, 99, so the bottom number changed from 1 to 99.

**2.** A user of the stack should not see `add`, `get`, `set` and `removeLast`.
`get` and `set` can read and change any number, even the bottom one.
`add` and `removeLast` do the same as `push` and `pop`, so they are not needed.
Only `size` is safe.

**3.** A NumberStack has an IntList, because it only uses the list to store
its numbers, but it must not allow everything a list allows.


## Task 2. Repair it with composition
NumberStack now has a private final IntList and only four public methods:
push, pop, peek and size. Each method delegates its work to the list.
The line `stack.set(0, 99)` no longer compiles, so I deleted it.

## Task 3. Add a shared history
NumberStack(String name, History history) keeps the name and the history.
Every push and pop writes a message, for example "A: push 7".
The history is created outside, so stacks A and B share it.

**Predictions for Main1 (D = 2):** 7, 2, 1, B: push 40, 7, B: push 7, 5.
The program printed the same values.


## Task 4. Two new counters
StepCounter adds step on each increment(). LimitedCounter increments only
while the value is less than the limit, using super.increment().
Main2 (D = 2) printed: Counter: 3, StepCounter: 12, LimitedCounter: 3 of 5,
then Counter: 8, StepCounter: 62, LimitedCounter: 5 of 5.
Clicker works with all three counters because of polymorphism.

## Task 5. Predict on paper
`new C().hi();` prints `A B C a b`.
The constructors run from the top: A, then B, then C.
C has no hi(), so it uses B's hi(), which calls super.hi() (prints "a ") and then prints "b ".
Direct superclass of C: B. Indirect superclasses: A and Object.


## Task 6. Break it on purpose
1. Without `super(start);`, Java adds `super()` with no arguments,
   but Counter has no constructor without arguments.
2. `value` is private in Counter, so LimitedCounter cannot see it.
   It must use `getValue()`.
3. `Increment()` is a different method from `increment()`, because Java is
   case-sensitive. It overrides nothing, so `@Override` gives an error.
4. An overriding method cannot have weaker access than the parent.
   `increment()` is public in Counter, so it must stay public.
5. 