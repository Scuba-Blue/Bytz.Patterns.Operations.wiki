**Summary**

The Bytz.Patterns.Operations NuGet is an implementation of a pattern that I have been using on production-level solutions as well as personal projects since 2010.

Conceptually, it is nothing more than an assembly-line.  An assembly-line that performs a series of steps on a "payload" that is processed through sequential operations that may or may not be executed conditionally.

By separating a process into logical, discrete steps, we can "pull-out" a single portion [or step] of a process and unit-test it with minimal configuration, since the number of dependencies is only what is needed for this particular operation.

This makes it easier to mock/configure and unit test in a somewhat atomic step.

**Getting Started**
The documentation will show examples of straightforward flows of operations, flows with bifurcations and recursive flows as well [please do not try this at home unless you are a trained professional. LOL]