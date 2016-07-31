## Queue

### Efficiency O(1)

A queue is a data structure that is somewhat like a stack, except that in a queue the first item inserted is the first to be
removed (First-In-First-Out, FIFO), while in a stack, the last item inserted is the first to be removed (LIFO). 

To avoid the problem of not being able to insert more items into the queue even when it’s not full, the Front and Rear arrows wrap around to the beginning of the array. The result is a circular queue (sometimes called a ring buffer).

**Methods explanation**

The **insert()** method assumes that the queue is not full. (It’s usually preferable to place the check for fullness in the insert() routine and cause an exception to be thrown if an attempt was made to insert into a
full queue.)
Normally, insertion involves incrementing rear and inserting at the cell rear now
points to. However, if rear is at the top of the array, at maxSize-1, then it must wrap
around to the bottom of the array before the insertion takes place. This is done by
setting rear to –1, so when the increment occurs, rear will become 0, the bottom of
the array. Finally, nItems is incremented.

The **remove()** method assumes that the queue is not empty.
Removal always starts by obtaining the value at front and then incrementing front.
However, if this puts front beyond the end of the array, it must then be wrapped
around to 0. The return value is stored temporarily while this possibility is checked.
Finally, nItems is decremented.

The **peek()** method is straightforward: It returns the value at front. Some implementations
allow peeking at the rear of the array as well; such routines are called something
like peekFront() and peekRear() or just front() and rear().

The **isEmpty()**, **isFull()**, and **size()** methods all rely on the nItems field, respectively
checking if it’s 0, if it’s maxSize, or returning its value.

**Efficiency of Queues**

As with a stack, items can be inserted and removed from a queue in O(1) time.