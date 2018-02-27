# **Implement merge sort in java**

### **Steps to implement Merge Sort:**

1) Divide the unsorted array into n partitions, each partition contains one element. Here the one element is considered as sorted.
2) Repeatedly merge partitioned units to produce new sublists until there is only 1 sublist remaining. This will be the sorted list at the end.

![](https://camo.githubusercontent.com/145e30b3afecd8ac8c9df2f133b693059386f964/687474703a2f2f7777772e6a617661326e6f766963652e636f6d2f696d616765732f6d657267655f736f72742e706e67)

3) Merge sort is a fast, stable sorting routine with guaranteed O(n*log(n)) efficiency. When sorting arrays, merge sort requires additional scratch space proportional to the size of the input array. Merge sort is relatively simple to code and offers performance typically only slightly below that of quicksort.