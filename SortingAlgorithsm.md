Big O notation
* describe the performance or complexity of an algorithm and how well it scales based on the size of the dataset.
* Big O specifically describes the worst-case scenario, and can be used to describe the execution time required or the space used (e.g. in memory or on disk) by an algorithm.

O(1)/Constant Complexity: 
* describes an algorithm that will always execute in the constant time (or space) regardless of the size of the input data set.

O(N)/Linear Complexity:
* O(N) describes an algorithm whose performance will grow linearly and in direct proportion to the size of the input data set.

O(N2)
* O(N2) represents an algorithm whose performance is directly proportional to the square of the size of the input data set. 
* This is common with algorithms that involve nested iterations over the data set.Deeper nested iterations will result in O(N3), O(N4) etc.

O(2N)

* O(2N) denotes an algorithm whose growth doubles with each additon to the input data set.

O(log N)/Logarithmic Complexity:


O(n log n)
* A nice combination of O(n) and O(log n)
* Normally there’s 2 parts to the sort, the first loop is O(n), the second is O(log n), combining to form O(n log n) 1 item takes 2 seconds, 10 items takes 12 seconds, 100 items takes 103 seconds.

Bubble Sort : -
 - sorting algorithm is comparison-based algorithm in which each pair of adjacent elements is compared and the elements are swapped if they are not in order.
 - average and worst case complexity are of Ο(n2) where n is the number of items.
 
Insertion Sort: -
- a sub-list is maintained which is always sorted. For example, the lower part of an array is maintained to be sorted. An element which is to be 'insert'ed in this sorted sub-list, has to find its appropriate place and then it has to be inserted there. Hence the name, insertion sort.

- The array is searched sequentially and unsorted items are moved and inserted into the sorted sub-list (in the same array). 

- Selection sort : - 
in-place comparison-based algorithm in which the list is divided into two parts, the sorted part at the left end and the unsorted part at the right end.
Initially, the sorted part is empty and the unsorted part is the entire list.
-The smallest element is selected from the unsorted array and swapped with the leftmost element, and that element becomes a part of the sorted array. This process continues moving unsorted array boundary by one element to the right.
- average and worst case complexities are of Ο(n2), where n is the number of items.

- Merge Sort : -

- Merge sort is a sorting technique based on divide and conquer technique. With worst-case time complexity being Ο(n log n), it is one of the most respected algorithms.
- Merge sort first divides the array into equal halves and then combines them in a sorted manner.

- Quick sort: -

-based on partitioning of array of data into smaller arrays. A large array is partitioned into two arrays one of which holds values smaller than the specified value say pivot, based on which the partition is made and another array holds values greater than the pivot value.



Binary Search : - 
=- works on the principle of divide and conquer. For this algorithm to work properly, the data collection should be in the sorted form


A Binary Search Tree (BST) is a tree in which all the nodes follow the below-mentioned properties −

The left sub-tree of a node has a key less than or equal to its parent node's key.

The right sub-tree of a node has a key greater than to its parent node's key.

Thus, BST divides all its sub-trees into two segments; the left sub-tree and the right sub-tree and can be defined as −