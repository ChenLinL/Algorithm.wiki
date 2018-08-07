Priority Queue
这个其实和完全二叉树有关。就是给于一个值一个位置。 

Binary Heaps
max-heap min-heap
left son is H[2i + 1] and right son is H[2i + 2], Parent is H[(i-1)/2]

mergesort


heap sort
storage: O(1)
Heapify: O(n)
total time is O(nlogn)
Heapify runs in O(n)

comparison-based sorting
based on Decision Tree model
worst case theta(nlogn)

Counting sort 
针对内部的变量可能出现不止一次

Bucket Sort
runs in O(n+N)
storage O(n+N)

Radix Sort
Useful for sorting multi-field keys (dates) (multi-digit numbers)
当排序一堆三位数时，可以先将所有的三位数按个位数大小排序，再按照十位数大小排序，最后按照百位数大小排序。

External Sorting


Polyphase Merge
就是比方说机器的内存只能一次取10个数字来运行，但是需要排序的有100个数字，那么就每次提取10个数字然后分别排序。
