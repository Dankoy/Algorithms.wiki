## Binary Search explanation.
### Proportional to log(N)

The find() method searches for a specified item by repeatedly dividing in half the range of array elements to be considered. The method looks like this:

	public int find(long searchKey) {
		int lowerBound = 0;
		int upperBound = nElems-1;
		int curIn;
		while(true)	{
			curIn = (lowerBound + upperBound ) / 2;
			if(a[curIn]==searchKey) {    // If element has been found
				return curIn; 
			}
			else if (lowerBound > upperBound) {   // If element has not been found
				return nElems;
			}
			else {// Range division
				if(a[curIn] < searchKey) {
				lowerBound = curIn + 1; // In upper part
				}
				else {
					upperBound = curIn - 1; // In lower part
				}
			}
		}
	}

The method begins by setting the lowerBound and upperBound variables to the first and last occupied cells in the array. Setting these variables specifies the range where the item we’re looking for, searchKey, may be found. Then, within the while loop, the current index, curIn, is set to the middle of this range.

If we’re lucky, curIn may already be pointing to the desired item, so we first check if this is true. If it is, we’ve found the item, so we return with its index, curIn.


Each time through the loop we divide the range in half. Eventually, the range will get so small that it can’t be divided any more. We check for this in the next statement: If lowerBound is greater than upperBound, the range has ceased to exist. (When lowerBound equals upperBound, the range is one and we need one more pass through the loop.) We can’t continue the search without a valid range, but we haven’t found the desired item, so we return nElems, the total number of items. This isn’t a valid index because the last filled cell in the array is nElems-1. The class user interprets this value to mean that the item wasn’t found.


If curIn is not pointing at the desired item, and the range is still big enough, we’re ready to divide the range in half. We compare the value at the current index, a[curIn], which is in the middle of the range, with the value to be found, searchKey.


If searchKey is larger, we know we should look in the upper half of the range. Accordingly, we move lowerBound up to curIn. Actually, we move it one cell beyond curIn because we’ve already checked curIn itself at the beginning of the loop.

If searchKey is smaller than a[curIn], we know we should look in the lower half of the range. So we move upperBound down to one cell below curIn.
