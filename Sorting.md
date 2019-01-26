## Sorting

## Quick Sort
* Choose a pivot - takes an array and start and end indices. Returns the index of chosen pivot. Which means chosen pivot value is at that index.
* Partition: Given an array, start and end indices and pivot index. Contract is: re-arrange the given array in such a way that all values less than pivot value are on the left and all the values greater than the pivot value are to the right of it. At the end return the final position of the pivot after partitioning the array. 
* Recurse on the 2 partitions separately. (start, p-1), (p + 1, end) 
* Base case: if start == end = captures array of size 1, and start > end (or start == end + 1).  

### Time Complexity
Worst case: partition: linear work. Each level of the execution tree is n, n-1, n-2, ...1. Work at partitioning the array at each level. this is order O(n^2)
Height of execution tree is the space complexity. 

Best case: Equal partitions in each level. (3,6,5,4,2,1, -1). Each level the work is divided equally..n, n/2, n/4s and so on. 

## Merge Sort

## Heap Sort
BST keep the data there is no guarantee that BST is going to be balanced. It gives us data in sorted order with in order traversal. This would give us the kth largest element in the data set. Or AVL and RBL trees are more balanced. But if our problem set is only to get a min and delete the min, those trees are an overkill. Hence, heap simplifies the need to get this.Array implementation can get complex when maintained in a sorted or an unsorted array. 
