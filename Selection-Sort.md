## Selection sorting explanation.
### Efficiency O(N2)
The selection sort performs the same number of comparisons as the bubble sort:
N*(N-1)/2. For 10 data items, this is 45 comparisons. However, 10 items require fewer
than 10 swaps. With 100 items, 4,950 comparisons are required, but fewer than 100
swaps. For large values of N, the comparison times will dominate, so we would have
to say that the selection sort runs in O(N2) time, just as the bubble sort did. However,
it is unquestionably faster because there are so few swaps. For smaller values of N,
the selection sort may in fact be considerably faster, especially if the swap times are
much larger than the comparison times.

The selection sort improves on the bubble sort by reducing the number of swaps necessary from O(N2) to O(N). Unfortunately, the number of comparisons remains O(N2).

	public void selectionSort() {
		int in, out, min;
		for (out = 0; out < nElems - 1; out++) {
			min = out;
			for (in = out + 1; in < nElems; in++) {
				if (a[in] < a[min]) {
					min = in;
				}
			}
			long tmp = a[out];
			a[out] = a[min];
			a[min] = tmp;
		}
	}

The outer loop, with loop variable out, starts at the beginning of the array (index 0) and proceeds toward higher indices. The inner loop, with loop variable in, begins at out and likewise proceeds to the right. At each new position of in, the elements a[in] and a[min] are compared. If a[in] is smaller, then min is given the value of in. At the end of the inner loop, min points to the minimum value, and the array elements pointed to by out and min are swapped.