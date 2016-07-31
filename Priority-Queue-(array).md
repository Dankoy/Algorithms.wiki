## Priority Queue based on array

### Efficiency 

* Insertion O(N)
* Deletion O(1)

A priority queue is a more specialized data structure than a stack or a queue.
However, it’s a useful tool in a surprising number of situations. Like an ordinary
queue, a priority queue has a front and a rear, and items are removed from the front.
However, in a priority queue, items are ordered by key value so that the item with
the lowest key (or in some implementations the highest key) is always at the front.
Items are inserted in the proper position to maintain the order.

Besides providing quick access to the item with the smallest key, you also want a
priority queue to provide fairly quick insertion. For this reason, priority queues are,
as we noted earlier, often implemented with a data structure called a heap. (In this project queue is based on array)

**Methods explanation**

The **insert()** method checks whether there are any items; if not, it inserts one at
index 0. Otherwise, it starts at the top of the array and shifts existing items upward
until it finds the place where the new item should go. Then it inserts the item and
increments nItems. 

The **remove()** method is simplicity itself: It decrements nItems and returns the item
from the top of the array. The **peekMin()** method is similar, except it doesn’t decrement
nItems. The **isEmpty()** and **isFull()** methods check if nItems is 0 or maxSize,
respectively.

**Efficiency of Priority Queues**

In the priority-queue implementation based on array, insertion runs in O(N) time,
while deletion takes O(1) time. 