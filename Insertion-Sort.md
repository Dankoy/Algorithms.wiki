## Insertion Sort explanation
### Efficiency O(N2)
In any case, like the other sort routines in this chapter, the insertion sort runs in
O(N2) time for random data.
For data that is already sorted or almost sorted, the insertion sort does much better.
When data is in order, the condition in the while loop is never true, so it becomes a
simple statement in the outer loop, which executes N-1 times. In this case the algorithm
runs in O(N) time. If the data is almost sorted, insertion sort runs in almost
O(N) time, which makes it a simple and efficient way to order a file that is only
slightly out of order.
However, for data arranged in inverse sorted order, every possible comparison and
shift is carried out, so the insertion sort runs no faster than the bubble sort.

In most cases the insertion sort is the best of the elementary sorts described in this
chapter. It still executes in O(N2) time, but it’s about twice as fast as the bubble sort
and somewhat faster than the selection sort in normal situations. It’s also not too
complex, although it’s slightly more involved than the bubble and selection sorts.
It’s often used as the final stage of more sophisticated sorts, such as quicksort.

	public void insertionSort() {
		int in, out;
		
		for (out = 1; out < nElems; out++ ) {
			long temp = a[out];
			in = out;
			while (in > 0 && a[in-1] >= temp) {
				a[in] = a[in-1];
				--in;
			}
			a[in] = temp;
		}
	}

In the outer for loop, out starts at 1 and moves right. It marks the leftmost unsorted
data. In the inner while loop, in starts at out and moves left, until either temp is
smaller than the array element there, or it can’t go left any further. Each pass
through the while loop shifts another sorted element one space right.