## Bubble Sorting explanation.
### Efficiency  O(N2)

	public void bubbleSort() {		//bubble sorting realization
		int out, in;
		for (out = nElems-1; out > 1; out--){    // outer loop (backward)
			for (in = 0; in < out; in++){    // inner loop (forward)
				if (a[in] > a[in+1]){    // out of order?
					long temp = a[one];    // swap them
					a[one] = a[two];
					a[two] = temp;
				}
			}
		}
	}

The bubble sort routine works like this: 

Start at the left end of the line and compare the two elements in positions 0 and 1. If the one on the left (in 0) is taller, you swap them. If the one on the right is taller, you don’t do anything. Then you move over one position and compare the elements in positions 1 and 2. Again, if the one on the left is taller, swap them.

You continue down the line this way until you reach the right end. You have by no means finished sorting the kids, but you do know that the biggest element is on the right.  Now you go back and start another pass from the left end of the line. Again, you go toward the right, comparing and swapping when appropriate.

You continue this process until all the players are in order.

