# Heap Algorithms Developer Handbook

## Convert Min-Heap to Max-Heap

### Description
Convert a min-heap to a max-heap. In a min-heap, parents are smaller than children. In a max-heap, parents are larger. It's like flipping a family tree where the biggest person becomes the head. For example, given the min-heap array [1, 3, 5, 7, 9, 2, 4, 6, 8, 0], which can be visualized as a tree where 1 is the root with children 3 and 5, and so on, the output would be a max-heap like [9, 8, 5, 7, 0, 2, 4, 6, 3, 1]. In the output, 9 would be the root, with 8 and 5 as its children, maintaining the max-heap property where each parent is greater than its children.

### Approach
Start from the last non-leaf node and work upward. For each node, swap with larger children to build a max-heap. Steps: 1. Converting a min-heap to a max-heap involves restructuring the heap to satisfy the max-heap property (every parent is greater than or equal to its children). 2. Since the input is already a min-heap, we can leverage the fact that all leaf nodes (approximately half of the nodes) already satisfy the max-heap property (as they have no children). 3. Steps of the algorithm: a. Start from the last non-leaf node (parent of the last element) and move upward to the root. b. For each node encountered, perform the 'heapify down' operation for a max-heap: Compare the current node with its children. If a child is larger, swap the current node with the largest child. Recursively heapify down from the swapped position to maintain the max-heap property. c. This process is applied to all non-leaf nodes, from bottom to top. 4. The key insight is that by starting from the last non-leaf node, we ensure that all subtrees below each node we process already satisfy the max-heap property. 5. Time Complexity: O(n) where n is the number of elements in the heap. Though heapify down takes O(log n) in the worst case, when performed on all n/2 non-leaf nodes, the overall complexity is O(n). 6. Space Complexity: O(log n) for the recursion stack in the worst case (tree height).

### Default Input
```
array = [1, 3, 5, 7, 9, 2, 4, 6, 8, 0]
```

### Code
```java
public int[] minToMaxHeap(int[] nums) {
    int n = nums.length;
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapifyDownMax(nums, i);
    }
    return nums;
}

private void heapifyDownMax(int[] arr, int ind) {
    int n = arr.length;
    int largestInd = ind;
    int left = 2 * ind + 1, right = 2 * ind + 2;
    if (left < n && arr[left] > arr[largestInd]) largestInd = left;
    if (right < n && arr[right] > arr[largestInd]) largestInd = right;
    if (largestInd != ind) {
        int temp = arr[largestInd]; arr[largestInd] = arr[ind]; arr[ind] = temp;
        heapifyDownMax(arr, largestInd);
    }
}
```

## Heap Sort

### Description
Sort an array using heap sort. Build a max-heap, then repeatedly take the largest element and put it at the end. It's like organizing items by always picking the biggest one first. For example, given the array [4, 10, 3, 5, 1], the sorting process would first build a max-heap [10, 5, 3, 4, 1], then repeatedly extract the maximum element and place it at the end of the array while maintaining the heap property for the remaining elements. After each extraction and heapification, the array would progress through states like [1, 5, 3, 4, 10], [1, 4, 3, 5, 10], [1, 3, 4, 5, 10], and finally [1, 3, 4, 5, 10], resulting in the sorted output.

### Approach
Two phases: build a max-heap, then extract maximums one by one. Steps: 1. Heap Sort is a comparison-based sorting algorithm that uses the binary heap data structure. 2. Steps of the algorithm: a. Build Phase: Transform the input array into a max-heap (every parent is greater than or equal to its children). This is done by applying the heapify down operation on all non-leaf nodes from bottom to top. b. Sort Phase: Extract elements from the heap one by one to build the sorted array: Swap the root (maximum element) with the last element of the heap. Reduce the heap size by one. Apply heapify down to the root to restore the max-heap property for the reduced heap. Repeat until the heap is empty. 3. The result is an array sorted in ascending order (smallest to largest). 4. The key insight is that after building the max-heap, the maximum element is always at the root. Each extraction places this maximum at the end of the array, gradually building the sorted result. 5. The heapify operation is customized to respect the current heap boundary during the sort phase. 6. Time Complexity: Build Phase: O(n) where n is the number of elements. Sort Phase: O(n log n) for n extractions with log n work each. Overall: O(n log n) for all cases (best, average, worst). 7. Space Complexity: O(1) for in-place sorting (plus O(log n) for the recursion stack). 8. Heap Sort is not stable (equal elements may be reordered) but is in-place (no extra array needed).

### Default Input
```
array = [4, 10, 3, 5, 1]
```

### Code
```java
public int[] heapSort(int[] nums) {
    buildMaxHeap(nums);
    int last = nums.length - 1;
    while (last > 0) {
        int temp = nums[0]; nums[0] = nums[last]; nums[last] = temp;
        last--;
        heapifyDownMax(nums, 0, last);
    }
    return nums;
}

public void buildMaxHeap(int[] nums) {
    int n = nums.length;
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapifyDownMax(nums, i, n - 1);
    }
}

private void heapifyDownMax(int[] arr, int ind, int last) {
    int largestInd = ind;
    int left = 2 * ind + 1, right = 2 * ind + 2;
    if (left <= last && arr[left] > arr[largestInd]) largestInd = left;
    if (right <= last && arr[right] > arr[largestInd]) largestInd = right;
    if (largestInd != ind) {
        int temp = arr[largestInd]; arr[largestInd] = arr[ind]; arr[ind] = temp;
        heapifyDownMax(arr, largestInd, last);
    }
}
```

## Kth Largest Element in Array

### Description
Find the kth largest element in an array. It's like finding the kth place winner in a competition. For example, in the array [3, 2, 1, 5, 6, 4] and k=2, the 2nd largest element is 5. If we sort the array in descending order, it becomes [6, 5, 4, 3, 2, 1], and the 2nd element is 5. Similarly, for the array [3, 2, 3, 1, 2, 4, 5, 5, 6] and k=4, the 4th largest element would be 4. Note that duplicate elements count individually in determining the kth largest (e.g., in a sorted array [6, 5, 5, 4, ...], the 2nd largest is 5 and the 3rd largest is also 5).

### Approach
Use a min-heap of size k. Keep only the k largest elements seen so far. The top of the heap is the kth largest. Steps: 1. This problem uses a min-heap of size k to efficiently find the kth largest element in an array. 2. Steps of the algorithm: a. Initialize a min-heap (priority queue) and add the first k elements from the array. In a min-heap, the smallest element is always at the top. b. For each remaining element in the array (from index k onwards): If the current element is greater than the smallest element in the heap (the top element), remove the top element and add the current element. Otherwise, ignore the current element as it cannot be among the k largest. c. After processing all elements, the top of the min-heap will be the kth largest element. 3. The key insight is that by maintaining a min-heap of exactly k elements that are currently the largest elements seen so far, the smallest of these k elements (at the top of the min-heap) is the kth largest element overall. 4. This approach efficiently handles both sorted and unsorted arrays without requiring a full sort. 5. Time Complexity: O(n log k) where n is the number of elements in the array. Adding or removing an element from the heap takes O(log k) time. We perform at most n such operations (one for each element in the array). 6. Space Complexity: O(k) for storing the k largest elements in the heap.

### Default Input
```
array = [3, 2, 1, 5, 6, 4]
k = 2
```

### Code
```java
public int kthLargestElement(int[] nums, int k) {
    PriorityQueue<Integer> pq = new PriorityQueue<>();
    for (int i = 0; i < k; i++) pq.add(nums[i]);
    for (int i = k; i < nums.length; i++) {
        if (nums[i] > pq.peek()) {
            pq.poll(); pq.add(nums[i]);
        }
    }
    return pq.peek();
}
```

## Validate Min-Heap

### Description
Check if an array is a valid min-heap. In a min-heap, every parent must be smaller than or equal to its children. It's like checking if a family tree follows the rule that parents are always younger than their kids. For a zero-indexed array representation of a binary heap, the children of a node at index i are located at indices 2i+1 and 2i+2 (if they exist). For example, [1, 3, 5, 7, 9, 2, 4, 6, 8, 0] is not a valid min-heap because the node at index 4 (value 9) has a child at index 9 (value 0), violating the min-heap property since 9 > 0. However, [1, 2, 3, 4, 5, 6, 7, 8, 9] would be a valid min-heap since every parent is less than or equal to its children (e.g., 1 at index 0 has children 2 and 3 at indices 1 and 2).

### Approach
Check all non-leaf nodes. For each parent, verify it's smaller than or equal to its children. Steps: 1. This problem involves validating whether an array represents a valid min-heap. 2. In a min-heap, every parent node must have a value less than or equal to its children. 3. Steps of the algorithm: a. Iterate through all non-leaf nodes in the array (from index 0 to n/2-1, where n is the array length). b. For each node at index i: Calculate the indices of its left child (2*i+1) and right child (2*i+2). Check if the left child exists and is less than the parent; if so, return false. Check if the right child exists and is less than the parent; if so, return false. c. If all parent-child relationships satisfy the min-heap property, return true. 4. The validation algorithm only needs to check non-leaf nodes since leaf nodes don't have children to compare with. 5. We can iterate from the bottom of the tree to the top (last non-leaf node to the root) or from the top to the bottom; the result will be the same. 6. Time Complexity: O(n) where n is the number of elements in the array. We check at most n/2 nodes (all non-leaf nodes). 7. Space Complexity: O(1) as we only use a constant amount of extra space.

### Default Input
```
array = [1, 3, 5, 7, 9, 2, 4, 6, 8, 0]
```

### Code
```java
public boolean isMinHeap(int[] nums) {
    int n = nums.length;
    for (int i = n / 2 - 1; i >= 0; i--) {
        int left = 2 * i + 1, right = 2 * i + 2;
        if (left < n && nums[left] < nums[i]) return false;
        if (right < n && nums[right] < nums[i]) return false;
    }
    return true;
}
```

## Build Min-Heap from Array

### Description
Transform an unsorted array into a min-heap. Arrange numbers so every parent is smaller than or equal to its children. It's like organizing a family tree where parents are always younger. For example, given the unsorted array [9, 4, 7, 1, -2, 6, 5], the output should be a valid min-heap like [-2, 1, 5, 4, 9, 6, 7]. In this min-heap representation, -2 is the root with children 1 and 5. The node 1 has children 4 and 9, while 5 has children 6 and 7. To visualize: -2 is at index 0, its children 1 and 5 are at indices 1 and 2, and their respective children are at indices 3-6, following the heap property that for a node at index i, its children are at indices 2i+1 and 2i+2.

### Approach
Start from the last non-leaf node and work upward. For each node, swap with smaller children to build a min-heap. Steps: 1. This problem involves converting an unsorted array into a min-heap, where every parent node is less than or equal to its children. 2. The most efficient approach is to use the 'bottom-up heapify' method, which starts from the last non-leaf node and moves up to the root. 3. Steps of the algorithm: a. Identify the last non-leaf node (parent of the last element), which is at index (n/2-1) where n is the array length. b. For each non-leaf node from this point up to the root (index 0), perform a 'heapify down' operation: Compare the current node with its children. If a child is smaller, swap the current node with the smallest child. Recursively heapify down from the swapped position to maintain the min-heap property. c. After processing all non-leaf nodes, the array will represent a valid min-heap. 4. The key insight is that leaf nodes (approximately half of the array) are already valid 1-element heaps, so we only need to process the non-leaf nodes. 5. This bottom-up approach is more efficient than inserting elements one by one into an initially empty heap. 6. Time Complexity: O(n) where n is the number of elements in the array. Though each heapify down operation takes O(log n) in the worst case, when applied to all non-leaf nodes in a specific order, the overall complexity is O(n). 7. Space Complexity: O(log n) for the recursion stack in the worst case (tree height).

### Default Input
```
array = [9, 4, 7, 1, -2, 6, 5]
```

### Code
```java
public int[] buildMinHeap(int[] nums) {
    int n = nums.length;
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapifyDownMin(nums, i);
    }
    return nums;
}

private void heapifyDownMin(int[] arr, int ind) {
    int n = arr.length;
    int smallest = ind, left = 2 * ind + 1, right = 2 * ind + 2;
    if (left < n && arr[left] < arr[smallest]) smallest = left;
    if (right < n && arr[right] < arr[smallest]) smallest = right;
    if (smallest != ind) {
        int temp = arr[smallest]; arr[smallest] = arr[ind]; arr[ind] = temp;
        heapifyDownMin(arr, smallest);
    }
}
```

## Adjust Min-Heap Value at Index

### Description
Update a value in a min-heap and fix the heap property. If the new value is smaller, bubble it up. If larger, sink it down. It's like adjusting a family tree when someone's age changes. For example, given the min-heap [1, 3, 5, 7, 9, 2, 4, 6, 8, 0], index 3 (value 7), and new value 0, we need to replace 7 with 0 and then restore the min-heap property. Since 0 is less than its parent 3 at index 1, we need to 'bubble up' the new value by swapping it with its parent. The resulting min-heap would be [0, 1, 5, 3, 9, 2, 4, 6, 8, 7]. Conversely, if we were to change the value at index 0 from 1 to 10, we would need to 'sink down' the new value by swapping it with its smallest child recursively, resulting in a different heap configuration.

### Approach
Compare new value with old. If smaller, bubble up. If larger, sink down. Steps: 1. This problem involves changing a value at a specific index in a min-heap and then restoring the min-heap property. 2. The approach depends on how the new value compares to the original value: a. If the new value is less than the original value: Update the value at the given index. Perform 'heapify up' to move the smaller value upward as needed: Compare the node with its parent. If the node is smaller than its parent, swap them. Continue this process upward until the heap property is restored. b. If the new value is greater than the original value: Update the value at the given index. Perform 'heapify down' to move the larger value downward as needed: Compare the node with its children. If a child is smaller, swap with the smallest child. Continue this process downward until the heap property is restored. 3. The algorithm efficiently handles both cases without rebuilding the entire heap. 4. Time Complexity: Heapify Up: O(log n) in the worst case (node moves all the way to the root). Heapify Down: O(log n) in the worst case (node moves all the way to a leaf). Overall: O(log n) where n is the number of elements in the heap. 5. Space Complexity: O(log n) for the recursion stack in the worst case (tree height).

### Default Input
```
array = [1, 3, 5, 7, 9, 2, 4, 6, 8, 0]
index = 3
val = 0
```

### Code
```java
public int[] adjustMinHeap(int[] nums, int ind, int val) {
    if (nums[ind] > val) {
        nums[ind] = val;
        heapifyUpMin(nums, ind);
    } else {
        nums[ind] = val;
        heapifyDownMin(nums, ind);
    }
    return nums;
}

private void heapifyUpMin(int[] arr, int ind) {
    int parent = (ind - 1) / 2;
    if (ind > 0 && arr[ind] < arr[parent]) {
        int temp = arr[ind]; arr[ind] = arr[parent]; arr[parent] = temp;
        heapifyUpMin(arr, parent);
    }
}

private void heapifyDownMin(int[] arr, int ind) {
    int n = arr.length;
    int smallest = ind, left = 2 * ind + 1, right = 2 * ind + 2;
    if (left < n && arr[left] < arr[smallest]) smallest = left;
    if (right < n && arr[right] < arr[smallest]) smallest = right;
    if (smallest != ind) {
        int temp = arr[smallest]; arr[smallest] = arr[ind]; arr[ind] = temp;
        heapifyDownMin(arr, smallest);
    }
}
```

