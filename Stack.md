## Stacks

### Efficiency O(1)

A stack allows access to only one data item: the last item inserted. If you remove this item, you can access the next-to-last item inserted, and so on. 

Placing a data item on the top of the stack is called pushing it. Removing it from the top of the stack is called popping it. These are the primary stack operations. A stack is said to be a Last-In-First-Out (LIFO) storage mechanism because the last item inserted is the first one to be removed. 

**StackX Class Methods and explanation**

The constructor creates a new stack of a size specified in its argument. The fields of
the stack are made up of a variable to hold its maximum size (the size of the array),
the array itself, and a variable top, which stores the index of the item on the top of
the stack.

The **push()** method increments top so it points to the space just above the previous
top and stores a data item there. Notice again that top is incremented before the item
is inserted.

The **pop()** method returns the value at top and then decrements top. This effectively
removes the item from the stack; it’s inaccessible, although the value remains in the
array (until another item is pushed into the cell).

The **peek()** method simply returns the value at top, without changing the stack.

The **isEmpty()** and **isFull()** methods return true if the stack is empty or full, respectively.
The top variable is at –1 if the stack is empty and maxSize-1 if the stack is full.

**Efficiency of Stacks**

Items can be both pushed and popped from the stack implemented in the StackX
class in constant O(1) time. That is, the time is not dependent on how many items
are in the stack and is therefore very quick. No comparisons or moves are necessary.