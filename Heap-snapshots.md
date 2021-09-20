The [VM service protocol](https://github.com/dart-lang/sdk/blob/main/runtime/vm/service/service.md) provides access to _heap snapshots_, a description of all the objects and references in the heap at some point in time. Tools such as Observatory provide analysis and visualization of these snapshots to help developers understand the memory usage of their applications.

* [Concepts](#concepts)
* [Advice](#concepts)

## Concepts

### Successors

The successors of an object are the objects it directly references, such as through an instance variable or an array element.

![Graph theory successors](images/successors.svg)
![Observatory successors](images/observatory-successors.png)

### Predecessors

The predecessors of an object are the objects that directly reference it.

![Graph theory predecessors](images/predecessors.svg)
![Observatory predecessors](images/observatory-predecessors.png)

### Dominators

In a heap [dominator](https://en.wikipedia.org/wiki/Dominator_(graph_theory)) tree, an object X is a parent of object Y if every path from the root to Y goes through X. This allows you to find "choke points" that are holding onto a lot of memory. If an object becomes garbage, all its children in the dominator tree become garbage as well.

![Graph theory dominators](images/dominators.svg)
![Observatory dominators](images/observatory-dominators.png)

### Owners

An object X is said to "own" object Y if X is the only object that references Y, or X owns the only object that references Y. In particular, objects "own" the space of any unshared lists or maps they reference.

![Graph theory owners](images/owners.svg)

## Advice