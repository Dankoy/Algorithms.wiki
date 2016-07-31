## Queue

### Efficiency O(1)

A queue is a data structure that is somewhat like a stack, except that in a queue the first item inserted is the first to be
removed (First-In-First-Out, FIFO), while in a stack, the last item inserted is the first to be removed (LIFO). 

To avoid the problem of not being able to insert more items into the queue even when it’s not full, the Front and Rear arrows wrap around to the beginning of the array. The result is a circular queue (sometimes called a ring buffer).

Efficiency of Queues

As with a stack, items can be inserted and removed from a queue in O(1) time.