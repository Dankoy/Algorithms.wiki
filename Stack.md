## Stacks

### Efficiency O(1)

A stack allows access to only one data item: the last item inserted. If you remove this item, you can access the next-to-last item inserted, and so on. 

Placing a data item on the top of the stack is called pushing it. Removing it from the top of the stack is called popping it. These are the primary stack operations. A stack is said to be a Last-In-First-Out (LIFO) storage mechanism because the last item inserted is the first one to be removed. 

Efficiency of Stacks

Items can be both pushed and popped from the stack implemented in the StackX
class in constant O(1) time. That is, the time is not dependent on how many items
are in the stack and is therefore very quick. No comparisons or moves are necessary.