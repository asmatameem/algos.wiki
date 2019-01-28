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
BST keep the data there is no guarantee that BST is going to be balanced. It gives us data in sorted order with in order traversal. This would give us the kth largest element in the data set. Or AVL and RBL trees are more balanced. But if our problem set is only to get a min and delete the min, those trees are an overkill.Array implementation can get complex when maintained in a sorted or an unsorted array. Unsorted array you are not doing anything, so doesn't make those operations faster. Hence, heap simplifies the need to get this - in middle of array and bst. 

Heaps have the property of being left complete binary tree. (you cannot have a right child without filling the left child). It grows level by level and within each level grows from left to right. Second property of heap (min heap) is that the parent should always be less than or equal to it's children. (parent < children). There is no guarantee of relationship between the siblings.

The reason we are able to keep heap so simple and left complete is because it's not as demanding like BST where left has to be less than parent and right has to be greater than parent. The benefit of this: it gives us a balanced tree that would give logarithmic time complexity for any operations. Also this makes it easier to store as an array - and the only reason we can do this is because of it being left complete. The array (initialized to an approx size depending on the dynamic data set) indices work in the following way: 
*  
