# Binary Search Developer Handbook (Mindmap Structured)

## Fundamental Search & Bounds

### Binary Search
#### Description
The classic binary search - find a target in a sorted array by repeatedly cutting the search space in half. It's like playing "higher or lower" but always guessing the middle. For example, in the array [-1, 0, 3, 5, 9, 12] with target 9, the algorithm would first check the middle element 3, then search the right half [5, 9, 12], and finally find 9 at index 4. If the target isn't found, the function should return -1. The binary search algorithm has a time complexity of O(log n), making it extremely efficient for large sorted arrays compared to linear search.

#### Approach
Keep dividing the search space in half until you find the target or run out of space. Steps: 1. Standard binary search implementation on sorted array. 2. Initialize search bounds: low = 0, high = array length - 1. 3. While low ≤ high, calculate mid point = (low + high) / 2. 4. If target == nums[mid], return mid (found target). 5. If target > nums[mid], search right half by setting low = mid + 1. 6. If target < nums[mid], search left half by setting high = mid - 1. 7. If loop exits without finding target, return -1 (not found). 8. Time complexity is O(log n), efficient for large sorted arrays.

#### Default Input
```
Property = Value
nums = [-1, 0, 3, 5, 9, 12]
target = 9
```

#### Code
```java
public int search(int[] nums, int target) {
    int n = nums.length;
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] == target)
            return mid;
        else if (target > nums[mid])
            low = mid + 1;
        else
            high = mid - 1;
    }
    return -1;
}
```

### Search Insert Position
#### Description
Find where to insert a target value in a sorted array to keep it sorted. If the target already exists, return its index. It's like finding the right spot in a sorted list. For example, in the array [1, 3, 5, 6] with target 5, the function would return 2 (the index of 5). If the target is 2, it should be inserted at index 1 between 1 and 3, so the function would return 1. This problem is essentially finding the lower bound (first position where an element ≥ target exists), which can be efficiently solved using binary search.

#### Approach
Find the first position where an element ≥ target exists - that's your insertion point. Use binary search to find this lower bound. Steps: 1. This is essentially finding the lower bound (first position ≥ target). 2. Initialize search bounds and default answer = array length (for target > all elements). 3. Use binary search: if nums[mid] ≥ target, this could be insertion point. 4. Update answer and search left half for potentially earlier position. 5. If nums[mid] < target, search right half. 6. Return final answer which is either index of target or its insertion position. 7. This approach works in O(log n) time and handles all cases including duplicates.

#### Default Input
```
Property = Value
nums = [1, 3, 5, 6]
target = 5
```

#### Code
```java
public int searchInsert(int[] nums, int target) {
    int n = nums.length;
    int low = 0, high = n - 1;
    int ans = n;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] >= target) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

### Lower Bound
#### Description
Find the lower bound of a value x - the first position where an element ≥ x appears. It's like finding where x would fit in a sorted list. For example, in the array [1, 2, 2, 3, 4, 5] with x = 2, the lower bound is index 1 (the first occurrence of 2). If x = 6, the lower bound would be index 6 (array length), indicating that no element is greater than or equal to 6. This operation is fundamental to many binary search applications and efficiently finds the insertion point for a new element while maintaining sorted order.

#### Approach
Use binary search to find the first element that's not smaller than x. Keep searching left even after finding a match to get the first occurrence. Steps: 1. Lower bound is the first position where element ≥ x appears. 2. Use binary search with default answer = array length (for x > all elements). 3. If nums[mid] ≥ x, this could be lower bound, update answer and search left. 4. Otherwise, search right half (x must be in higher portion). 5. Continue until search space is exhausted. 6. This approach guarantees finding the correct lower bound in O(log n) time. 7. For duplicate elements, it returns index of the first occurrence. 8. If x doesn't exist, returns insertion point (or array length).

#### Default Input
```
Property = Value
nums = [1, 2, 2, 3, 4, 5]
x = 2
```

#### Code
```java
public int lowerBound(int[] nums, int x) {
    int low = 0, high = nums.length - 1;
    int ans = nums.length;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] >= x) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

### Upper Bound
#### Description
Find the upper bound of a value x - the first position where an element > x appears. It's like finding where x's territory ends. For example, in the array [1, 2, 2, 3, 4, 5] with x = 2, the upper bound is index 3 (the element 3), since it's the first element strictly greater than 2. If x = 5, the upper bound would be index 6 (array length), indicating no element is strictly greater than 5. This operation complements lower bound and is useful for finding ranges and counting occurrences of elements in sorted arrays.

#### Approach
Similar to lower bound, but look for the first element strictly greater than x. Steps: 1. Upper bound is the first position where element > x appears. 2. Similar to lower bound, but condition is nums[mid] > x (strictly greater). 3. Use binary search with default answer = array length (for x ≥ all elements). 4. If nums[mid] > x, this could be upper bound, update answer and search left. 5. Otherwise, search right half. 6. For duplicate elements, it returns index just after the last occurrence. 7. If all elements ≤ x, returns array length. 8. This is useful for finding ranges and counting occurrences in sorted arrays.

#### Default Input
```
Property = Value
nums = [1, 2, 2, 3, 4, 5]
x = 2
```

#### Code
```java
public int upperBound(int[] nums, int x) {
    int low = 0, high = nums.length - 1;
    int ans = nums.length;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] > x) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

### Rose Garden
#### Description
Find the minimum days needed to make m bouquets, where each bouquet needs k adjacent flowers. Each flower blooms on a specific day. It's like waiting for enough flowers to bloom in a row. For example, with bloom days [1,10,3,10,2], k=1 flowers per bouquet, and m=2 bouquets needed, we can make first bouquet on day 1 using the first flower and second bouquet on day 2 using the last flower, so answer is 2. Return -1 if it's impossible to make m bouquets. The solution uses binary search on possible days between minimum and maximum bloom days in the array.

#### Approach
Use binary search to find the minimum day when you can make m bouquets. For each day, check if enough adjacent flowers have bloomed. Steps: 1. First check if making m bouquets is possible: need at least m*k flowers total. 2. The answer must lie between minimum and maximum bloom day in the array. 3. Use binary search on this range to find minimum viable day. 4. For each potential day, check if we can make m bouquets of k adjacent flowers. 5. Helper function: count adjacent flowers that have bloomed by given day. 6. If we can make ≥ m bouquets, record day as potential answer and search for earlier day. 7. Otherwise, search for later day. 8. Return the minimum viable day, or -1 if impossible.

#### Default Input
```
Property = Value
k = 1
m = 2
nums = [1, 10, 3, 10, 2]
```

#### Code
```java
public int roseGarden(int[] nums, int k, int m) {
    int n = nums.length;
    long val = (long) m * k;
    if (val > n) return -1;
    int mini = Integer.MAX_VALUE, maxi = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        mini = Math.min(mini, nums[i]);
        maxi = Math.max(maxi, nums[i]);
    }
    int left = mini, right = maxi, ans = -1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (possibleRoseGarden(nums, mid, m, k)) {
            ans = mid;
            right = mid - 1;
        } else {
            left = mid + 1;
        }
    }
    return ans;
}

private boolean possibleRoseGarden(int[] nums, int day, int m, int k) {
    int n = nums.length;
    int cnt = 0;
    int noOfB = 0;
    for (int i = 0; i < n; i++) {
        if (nums[i] <= day) {
            cnt++;
        } else {
            noOfB += (cnt / k);
            cnt = 0;
        }
    }
    noOfB += (cnt / k);
    return noOfB >= m;
}
```

### Minimum Rate to Eat Bananas
#### Description
Koko wants to eat all bananas in h hours. Koko can eat k bananas per hour, and must finish each pile in one hour (even if the pile is smaller than k). Find the minimum eating speed k. It's like finding the right pace to finish work on time. For example, with piles [3,6,7,11] and h=8 hours, if k=4, Koko would take 1 hour for 3 bananas, 2 hours for 6 bananas (ceil(6/4)), 2 hours for 7 bananas, and 3 hours for 11 bananas, totaling 8 hours. The solution uses binary search on possible speeds between 1 and the maximum pile size to find the minimum viable speed.

#### Approach
Use binary search to find the minimum speed that lets Koko finish in h hours. For each speed, calculate total hours needed. Steps: 1. The minimum eating speed is 1, maximum is the largest pile size. 2. Use binary search on this range to find minimum viable rate. 3. For each potential rate, calculate total hours needed to eat all piles. 4. Hours per pile = ceil(pile_size / rate). 5. If total hours ≤ h, rate works but might not be minimum; search for lower rate. 6. If total hours > h, rate is too slow; search for higher rate. 7. Return the minimum viable rate. 8. This approach finds optimal rate in O(n log m) time where m is max pile size.

#### Default Input
```
Property = Value
h = 8
nums = [3, 6, 7, 11]
```

#### Code
```java
public int minimumRateToEatBananas(int[] nums, int h) {
    int low = 1, high = findMaxBananas(nums);
    while (low <= high) {
        int mid = (low + high) / 2;
        int totalH = calculateTotalHours(nums, mid);
        if (totalH <= h) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return low;
}

private int findMaxBananas(int[] nums) {
    int maxi = Integer.MIN_VALUE;
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        maxi = Math.max(maxi, nums[i]);
    }
    return maxi;
}

private int calculateTotalHours(int[] nums, int hourly) {
    int totalH = 0;
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        totalH += Math.ceil((double) nums[i] / (double) hourly);
    }
    return totalH;
}
```

### Search Range
#### Description
Find the starting and ending position of a target in a sorted array. It's like finding where a number's territory begins and ends. For example, in array [5,7,7,8,8,10] and target=8, the result should be [3,4] as 8 appears at positions 3 and 4 (0-based indexing). If target=6, return [-1,-1] as 6 is not in the array. The solution uses two modified binary searches: one to find the leftmost occurrence by continuing to search left even after finding the target, and another to find the rightmost occurrence by continuing to search right. This handles duplicates efficiently while maintaining O(log n) complexity.

#### Approach
Use two binary searches - one finds the first occurrence (keep searching left), the other finds the last occurrence (keep searching right). Steps: 1. Use two separate modified binary search operations. 2. First binary search to find leftmost (first) occurrence of target: If nums[mid] == target, mark position and continue search in left half. This moves towards first occurrence even if target is already found. 3. Second binary search to find rightmost (last) occurrence of target: If nums[mid] == target, mark position and continue search in right half. This moves towards last occurrence even if target is already found. 4. If first occurrence isn't found, return [-1, -1] as target isn't present. 5. Otherwise return [first, last] positions. 6. This approach has O(log n) time complexity, maintaining binary search efficiency.

#### Default Input
```
Property = Value
nums = [5, 7, 7, 8, 8, 10]
target = 8
```

#### Code
```java
public int[] searchRange(int[] nums, int target) {
    int first = firstOccurrence(nums, target);
    if(first == -1) return new int[]{-1, -1};
    int last = lastOccurrence(nums, target);
    return new int[]{first, last};
}

private int firstOccurrence(int[] nums, int target) {
    int low = 0, high = nums.length - 1;
    int first = -1;
    while(low <= high) {
        int mid = low + (high - low) / 2;
        if(nums[mid] == target) {
            first = mid;
            high = mid - 1;
        } else if(nums[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return first;
}

private int lastOccurrence(int[] nums, int target) {
    int low = 0, high = nums.length - 1;
    int last = -1;
    while(low <= high) {
        int mid = low + (high - low) / 2;
        if(nums[mid] == target) {
            last = mid;
            low = mid + 1;
        } else if(nums[mid] < target) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return last;
}
```

## Rotated & Structural Arrays

### Find K Rotation
#### Description
Find how many times a sorted array has been rotated. A rotation is like taking cards from the top of a deck and putting them at the bottom. When an array is rotated k times, the minimum element appears at index k - that's your answer! For example, if the original sorted array was [2, 3, 6, 12, 15, 18] and it's rotated to [15, 18, 2, 3, 6, 12], then it has been rotated 2 times. The problem can be solved by finding the index of the minimum element using binary search.

#### Approach
Find the minimum element's index - that's your rotation count. Use binary search by comparing with the rightmost element to figure out which half has the minimum. Steps: 1. When a sorted array is rotated k times, the minimum element is at index k. 2. Use binary search to find this minimum element efficiently. 3. Compare nums[mid] with nums[high]: if nums[mid] > nums[high], minimum is in right half. 4. Otherwise, minimum is in left half (including mid). 5. Continue narrowing search space until low == high (single element). 6. The final value of low is the rotation count (index of minimum element). 7. This approach works in O(log n) time, even with duplicates.

#### Default Input
```
Property = Value
nums = [15, 18, 2, 3, 6, 12]
```

#### Code
```java
public int findKRotation(int[] nums) {
    int n = nums.length;
    int low = 0, high = n - 1;
    while (low < high) {
        int mid = (low + high) / 2;
        if (nums[mid] > nums[high]) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}
```

### Find Minimum in Rotated Sorted Array
#### Description
Find the minimum element in a rotated sorted array. A rotated sorted array is like a sorted list that got cut and the pieces swapped. The minimum is where the array "wraps around" - where it jumps from high to low. For example, the array [3, 4, 5, 1, 2] is a rotated version of [1, 2, 3, 4, 5], rotated at index 3. The minimum element is 1, which is the point where the array wraps around. This problem can be efficiently solved using binary search by comparing the middle element with the last element.

#### Approach
The minimum is where the array wraps around. Use binary search by comparing with the rightmost element to figure out which half has the minimum. Steps: 1. The minimum element is the only one whose previous element is greater (or it's the first element). 2. Use binary search to efficiently locate this inflection point. 3. Compare nums[mid] with nums[high]: if nums[mid] > nums[high], minimum is in right half. 4. Otherwise, minimum is in left half (including mid). 5. Narrow search space until low == high (single element). 6. Return the element at index low. 7. This approach works in O(log n) time complexity.

#### Default Input
```
Property = Value
nums = [3, 4, 5, 1, 2]
```

#### Code
```java
public int findMin(int[] nums) {
    int n = nums.length;
    int low = 0, high = n - 1;
    while (low < high) {
        int mid = (low + high) / 2;
        if (nums[mid] > nums[high]) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return nums[low];
}
```

### Find Peak Element
#### Description
Find any peak element in an array. A peak is like the top of a hill - it's higher than its neighbors. For edge elements, you only compare with one neighbor. For example, in the array [1, 2, 1, 3, 5, 6, 4], both 2 and 6 are peak elements. If we visualize the array as a mountain range, we need to find any peak. The problem guarantees that there is at least one peak, and the solution must run in O(log n) time. The approach uses a modified binary search that always moves toward a guaranteed peak by following the ascending slope.

#### Approach
Always walk uphill - if you're going up, keep going that direction and you'll find a peak. Use binary search that follows the ascending slope. Steps: 1. A peak element is greater than both its neighbors (or edge element with one neighbor). 2. Use modified binary search to efficiently find any peak element. 3. For each mid position, compare with next element (mid+1). 4. If nums[mid] < nums[mid+1], a peak must exist on right side (ascending slope). 5. Otherwise, a peak must exist on left side or at mid itself (descending slope). 6. Continue narrowing search space until left == right (single element). 7. This approach guarantees finding a peak in O(log n) time. 8. Note: Problem states array edges are considered -∞ for simplicity.

#### Default Input
```
Property = Value
nums = [1, 2, 1, 3, 5, 6, 4]
```

#### Code
```java
public int findPeakElement(int[] nums) {
    int n = nums.length;
    int low = 0, high = n - 1;
    while (low < high) {
        int mid = (low + high) / 2;
        if (nums[mid] < nums[mid + 1]) {
            low = mid + 1;
        } else {
            high = mid;
        }
    }
    return low;
}
```

### Find Peak Element in 2D Array
#### Description
Find a peak element in a 2D matrix. A peak is higher than all its neighbors (up, down, left, right). It's like finding the highest point in a landscape. For example, in the matrix [[1, 4], [3, 2]], element 4 is a peak because it's greater than all its neighbors (1, 3, 2). The efficient approach uses binary search on columns: for each column, find the maximum element, then check if it's greater than its left and right neighbors. If it is, we've found a peak. If not, continue the search in the half that contains a larger neighbor.

#### Approach
Use binary search on columns to reduce the 2D problem to 1D. For each column, find its maximum, then check if it's a peak. Steps: 1. Find peak using binary search on columns to reduce dimensionality. 2. For each column mid, find row with maximum value in that column. 3. Check if this element is greater than its left and right neighbors. 4. If yes, we found a peak element (2D peak). 5. If left neighbor is greater, search left half (peak must exist there). 6. If right neighbor is greater, search right half (peak must exist there). 7. Handle edge cases by considering out-of-bounds values as MIN_VALUE. 8. This approach achieves O(m log n) time complexity where m is number of rows.

#### Default Input
```
Property = Value
arr = _complex array_
```

#### Code
```java
public int[] findPeakElement2D(int[][] arr) {
    int n = arr.length;
    int m = arr[0].length;
    int low = 0, high = m - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        int row = maxElement(arr, mid);
        int left = mid - 1 >= 0 ? arr[row][mid - 1] : Integer.MIN_VALUE;
        int right = mid + 1 < m ? arr[row][mid + 1] : Integer.MIN_VALUE;
        if (arr[row][mid] > left && arr[row][mid] > right) {
            return new int[]{row, mid};
        } else if (left > arr[row][mid]) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return new int[]{-1, -1};
}

private int maxElement(int[][] arr, int col) {
    int n = arr.length;
    int max = Integer.MIN_VALUE;
    int index = -1;
    for (int i = 0; i < n; i++) {
        if (arr[i][col] > max) {
            max = arr[i][col];
            index = i;
        }
    }
    return index;
}
```

### Single Non-Duplicate
#### Description
Find the single element in a sorted array where every other element appears exactly twice. It's like finding the odd one out in pairs. The key insight is that in a normally paired array, the first occurrence of each number is at an even index (0, 2, 4...). The presence of a single element shifts this pattern for all elements after it. For example, in the array [1, 1, 2, 3, 3, 4, 4, 8, 8], the single element is 2. Using this property, we can apply binary search by checking the index parity and neighboring elements at each step to determine which half contains the single element.

#### Approach
Use the pattern that pairs start at even indices. If this pattern breaks, the single element is nearby. Steps: 1. Key observation: in normal paired array, first occurrence of each number is at even index. 2. Single element disrupts this pattern for all subsequent pairs. 3. First check edge cases: if first or last element is single, return it. 4. Use binary search on remaining elements (indices 1 to n-2). 5. If mid element has no matching neighbors, it's the single element. 6. Otherwise check index parity pattern: if mid is odd and matches previous, or mid is even and matches next. 7. If pattern is as expected, single element is in right half; otherwise, in left half. 8. This approach finds single element in O(log n) time without additional space.

#### Default Input
```
Property = Value
nums = [1, 1, 2, 3, 3, 4, 4, 8, 8]
```

#### Code
```java
public int singleNonDuplicate(int[] nums) {
    int n = nums.length;
    if (n == 1) return nums[0];
    if (nums[0] != nums[1]) return nums[0];
    if (nums[n - 1] != nums[n - 2]) return nums[n - 1];
    int low = 1, high = n - 2;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] != nums[mid + 1] && nums[mid] != nums[mid - 1]) {
            return nums[mid];
        }
        if ((mid % 2 == 1 && nums[mid] == nums[mid - 1])
            \
```

### Search in Rotated Sorted Array
#### Description
Search for a target in a rotated sorted array. A rotated sorted array is like a sorted list that got cut and the pieces swapped. The key insight is that at any point, at least one half of the array must be sorted. For example, [4, 5, 6, 7, 0, 1, 2] is a rotation of [0, 1, 2, 4, 5, 6, 7]. To search for target 0, we determine which half is sorted and check if the target lies in that range, eliminating half of the array in each step, maintaining the O(log n) time complexity of binary search even with the rotation.

#### Approach
At least one half is always sorted - figure out which one and search there if the target could be in it. Steps: 1. In a rotated sorted array, at least one half is always sorted. 2. Use modified binary search to handle rotation. 3. For each mid position, first check if target == nums[mid]. 4. Then determine which half is sorted by comparing nums[low] with nums[mid]. 5. If left half is sorted (nums[low] ≤ nums[mid]), check if target is in this sorted range. 6. If right half is sorted (nums[mid] < nums[low]), check if target is in this sorted range. 7. Continue search in the half that could contain target. 8. This approach maintains O(log n) time complexity despite rotation.

#### Default Input
```
Property = Value
nums = [4, 5, 6, 7, 0, 1, 2]
target = 0
```

#### Code
```java
public int searchInRotatedArray(int[] nums, int target) {
    int low = 0, high = nums.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] == target) return mid;
        if (nums[low] <= nums[mid]) {
            if (nums[low] <= target && target <= nums[mid]) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        } else {
            if (nums[mid] <= target && target <= nums[high]) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
    }
    return -1;
}
```

### Search in Rotated Sorted Array II
#### Description
Search for a target in a rotated sorted array that may contain duplicates. This is trickier because when arr[low] = arr[mid] = arr[high], we can't tell which half is sorted. For example, in the array [2, 5, 6, 0, 0, 1, 2], to search for target 0, we must handle duplicates. The key challenge is that when all three values are equal, we must shrink the search space by incrementing low and decrementing high. This can degrade the worst-case time complexity to O(n) if the array contains all duplicates, but it remains efficient for most practical cases.

#### Approach
When you can't tell which half is sorted (all three values equal), shrink the search space. Otherwise, proceed like the non-duplicate version. Steps: 1. Extension of previous problem with duplicates allowed. 2. Key difference: when arr[low] = arr[mid] = arr[high], can't determine which half is sorted. 3. In this case, shrink search space by incrementing low and decrementing high. 4. Rest of approach is similar to non-duplicate version: 5. Determine which half is sorted and check if target is in that sorted range. 6. Continue search in appropriate half. 7. Worst case becomes O(n) if array contains all duplicates. 8. Return boolean instead of index since we only care if target exists.

#### Default Input
```
Property = Value
arr = [2, 5, 6, 0, 0, 1, 2]
target = 0
```

#### Code
```java
public boolean searchInRotatedArrayII(int[] arr, int target) {
    int n = arr.length;
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (arr[mid] == target) return true;
        if (arr[low] == arr[mid] && arr[mid] == arr[high]) {
            low = low + 1;
            high = high - 1;
            continue;
        }
        if (arr[low] <= arr[mid]) {
            if (arr[low] <= target && target <= arr[mid]) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        } else {
            if (arr[mid] <= target && target <= arr[high]) {
                low = mid + 1;
            } else {
                high = mid - 1;
            }
        }
    }
    return false;
}
```

## Search on Answer Space (Optimization)

### Aggressive Cows
#### Description
Place k cows in stalls so the smallest gap between any two cows is as large as possible. It's like arranging seats at a party where you want everyone to have maximum personal space. Given stall positions and number of cows, find the biggest minimum distance you can guarantee. For example, with stall positions [1, 2, 4, 8, 9] and 3 cows, the optimal placement would put cows at positions 1, 4, and 9, giving a minimum distance of 3 between any two cows. This problem uses binary search on the answer space to efficiently find the maximum possible minimum distance.

#### Approach
Sort stalls first, then use binary search to find the maximum minimum distance. For each potential distance, check if you can actually place all cows that far apart. Steps: 1. First sort the array of stall positions. 2. Apply binary search on possible minimum distances (from 1 to max possible distance). 3. For each mid value (potential minimum distance), check if it's feasible. 4. Feasibility check: place first cow at first stall, then try to place remaining cows. 5. For each stall, place a cow if distance from last placed cow >= current minimum distance. 6. If we can place all k cows, the current distance is feasible, search for larger distances. 7. Otherwise, search for smaller distances. 8. Return the maximum feasible distance (high pointer after binary search).

#### Default Input
```
Property = Value
k = 3
nums = [1, 2, 4, 8, 9]
```

#### Code
```java
public int aggressiveCows(int[] nums, int k) {
    Arrays.sort(nums);
    int low = 1, high = nums[nums.length - 1] - nums[0];
    while (low <= high) {
        int mid = (low + high) / 2;
        if (canWePlace(nums, mid, k)) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return high;
}

private boolean canWePlace(int[] nums, int dist, int cows) {
    int cntCows = 1, last = nums[0];
    for (int i = 1; i < nums.length; i++) {
        if (nums[i] - last >= dist) {
            cntCows++;
            last = nums[i];
        }
        if (cntCows >= cows) return true;
    }
    return false;
}
```

### Find Floor and Ceil
#### Description
Find both the floor and ceiling of a number x in a sorted array. Think of floor as the largest number that's not bigger than x, and ceiling as the smallest number that's not smaller than x. It's like finding the closest numbers above and below a target on a number line. For example, in the array [1, 2, 8, 10, 10, 12, 19] with x = 5, the floor is 2 (largest element ≤ 5) and the ceiling is 8 (smallest element ≥ 5). If no floor exists, return -1 for that value; similarly for ceiling.

#### Approach
Use two separate binary searches - one for floor, one for ceiling. For floor, search for the largest element ≤ x. For ceiling, search for the smallest element ≥ x. Steps: 1. Floor of x is the largest element in array ≤ x. 2. Ceil of x is the smallest element in array ≥ x. 3. First binary search for floor: if nums[mid] ≤ x, update floor and search right half. 4. Otherwise search left half for floor. 5. Second binary search for ceil: if nums[mid] ≥ x, update ceil and search left half. 6. Otherwise search right half for ceil. 7. Return -1 for floor/ceil if no suitable element exists. 8. This approach leverages binary search for O(log n) efficiency.

#### Default Input
```
Property = Value
nums = [1, 2, 8, 10, 10, 12, 19]
x = 5
```

#### Code
```java
public int[] findFloorAndCeil(int[] nums, int x) {
    int n = nums.length;
    int floor = -1, ceil = -1;
    int low = 0, high = n - 1;
    // Find floor
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] <= x) {
            floor = nums[mid];
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    low = 0; high = n - 1;
    // Find ceil
    while (low <= high) {
        int mid = (low + high) / 2;
        if (nums[mid] >= x) {
            ceil = nums[mid];
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return new int[] { floor, ceil };
}
```

### Allocate Minimum Number of Pages
#### Description
Distribute books to students so the student with the most pages has as few pages as possible. Books must be given contiguously - you can't split a book. It's like dividing a stack of work fairly. For example, with books [12, 34, 67, 90] and 2 students, the optimal allocation would be [12, 34, 67] to the first student (113 pages) and [90] to the second student (90 pages), resulting in a maximum of 113 pages assigned. The approach uses binary search on the possible maximum pages and checks if each amount is feasible.

#### Approach
Use binary search to find the minimum possible maximum pages. For each potential maximum, check if you can actually distribute all books without exceeding it. Steps: 1. The minimum possible answer is the maximum element (one book per student). 2. The maximum possible answer is sum of all elements (all books to one student). 3. Use binary search on this range to find optimal allocation. 4. For each mid value (potential max pages), check if it's feasible. 5. Feasibility check: assign books sequentially to students, counting number needed. 6. If required students ≤ available, mid is feasible, try a smaller value. 7. Otherwise, try a larger value. 8. Return the smallest feasible value. 9. Special case: if students > books, return -1 (impossible allocation).

#### Default Input
```
Property = Value
nums = [12, 34, 67, 90]
students = 2
```

#### Code
```java
public int findPages(int[] nums, int students) {
    int n = nums.length;
    if (students > n) return -1;
    int low = Arrays.stream(nums).max().getAsInt();
    int high = Arrays.stream(nums).sum();
    int result = -1;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (canAllocate(nums, students, mid)) {
            result = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return result;
}

private boolean canAllocate(int[] nums, int students, int maxPages) {
    int count = 1, pages = 0;
    for (int num : nums) {
        if (pages + num > maxPages) {
            count++;
            pages = num;
            if (count > students) return false;
        } else {
            pages += num;
        }
    }
    return true;
}
```

### Smallest Divisor
#### Description
Find the smallest divisor so that when you divide all array elements by it (rounding up), the sum of results is ≤ limit. It's like finding the right size container that fits everything. For example, with array [1, 2, 5, 9] and limit 6, the divisor 5 gives division results [1, 1, 1, 2] (ceiling of 1/5, 2/5, 5/5, and 9/5), which sum to 5 ≤ 6. The smallest such divisor is 5. This problem can be efficiently solved using binary search on the possible divisor values from 1 to the maximum element in the array.

#### Approach
Use binary search to find the smallest divisor that works. For each potential divisor, check if the sum of ceiling divisions is ≤ limit. Steps: 1. The smallest possible divisor is 1, and largest is maximum element in array. 2. Use binary search on this range to find smallest valid divisor. 3. For each potential divisor mid, calculate sum of division results. 4. Division result for each element is ceiling of nums[i]/divisor. 5. If sum ≤ limit, current divisor works but might not be smallest; search left half. 6. If sum > limit, current divisor is too small; search right half. 7. Return low after search ends (smallest divisor satisfying condition). 8. Edge case: if array length > limit, no solution exists (return -1).

#### Default Input
```
Property = Value
limit = 6
nums = [1, 2, 5, 9]
```

#### Code
```java
public int smallestDivisor(int[] nums, int limit) {
    int n = nums.length;
    if (n > limit) return -1;
    int maxi = Integer.MIN_VALUE;
    for (int i = 0; i < n; i++) {
        maxi = Math.max(maxi, nums[i]);
    }
    int low = 1, high = maxi;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (sumByD(nums, mid) <= limit) {
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return low;
}

private int sumByD(int[] nums, int limit) {
    int n = nums.length;
    int sum = 0;
    for (int i = 0; i < n; i++) {
        sum += Math.ceil((double)nums[i] / (double)limit);
    }
    return sum;
}
```

### Floor Square Root
#### Description
Find the floor of the square root of a number - the largest integer whose square is ≤ n. It's like finding the biggest whole number that fits when squared. For example, the floor square root of 17 is 4, since 4² = 16 ≤ 17 and 5² = 25 > 17. This problem can be solved efficiently using binary search on possible values from 1 to n. For each middle value, we check if its square is less than or equal to n, and continue searching accordingly. This approach achieves O(log n) time complexity without using any built-in square root functions or floating-point operations.

#### Approach
Use binary search to find the largest number whose square is ≤ n. Steps: 1. The floor square root is largest integer x where x*x ≤ n. 2. Search range is from 1 to n (inclusive). 3. For each mid value, calculate val = mid*mid. 4. If val ≤ n, mid could be the answer but there might be larger values; search right. 5. If val > n, mid is too large; search left. 6. Use long data type to handle large numbers and prevent overflow. 7. After search ends, high pointer contains the floor square root. 8. This approach finds square root in O(log n) time without floating-point operations.

#### Default Input
```
Property = Value
n = 17
```

#### Code
```java
public long floorSqrt(long n) {
    long low = 1, high = n;
    while (low <= high) {
        long mid = (low + high) / 2;
        long val = mid * mid;
        if (val <= n) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return high;
}
```

### Nth Root of M
#### Description
Find the nth root of a number m - the number that when raised to the nth power equals m. For example, the 3rd root (cube root) of 27 is 3, since 3³ = 27. If no exact integer root exists, return -1. This problem generalizes the square root problem and can be solved efficiently using binary search on the potential root values from 1 to m. For each middle value, we carefully compute its nth power and compare with m to determine if we should search in the left or right half, being careful to avoid integer overflow in the calculations.

#### Approach
Use binary search to find the number whose nth power equals m. Be careful with overflow when computing powers. Steps: 1. The nth root of m is the number x where x^n = m. 2. Use binary search on possible values from 1 to m. 3. For each mid value, compute mid^n and compare with m. 4. Use helper function that returns: 0 if mid^n < m, 1 if mid^n = m, 2 if mid^n > m. 5. If mid^n = m, return mid as exact nth root. 6. If mid^n < m, search right half for potentially larger root. 7. If mid^n > m, search left half for potentially smaller root. 8. If no exact integer root exists, return -1. 9. Use optimization to prevent overflow in calculations.

#### Default Input
```
Property = Value
m = 27
n = 3
```

#### Code
```java
public int nthRoot(int n, int m) {
    int low = 1, high = m;
    while (low <= high) {
        int mid = (low + high) / 2;
        int midN = nthRootFunc(mid, n, m);
        if (midN == 1) {
            return mid;
        } else if (midN == 0) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return -1;
}

private int nthRootFunc(int mid, int n, int m) {
    long ans = 1;
    for (int i = 1; i <= n; i++) {
        ans *= mid;
        if (ans > m) return 2;
    }
    if (ans == m) return 1;
    return 0;
}
```

### Minimize Maximum Distance to Gas Station
#### Description
Add k new gas stations along a road to minimize the maximum distance between any two adjacent stations. It's like spacing out rest stops evenly. For example, with stations at positions [1,2,3,4,5,6,7,8,9,10] and k=9 new stations to add, we want to place the new stations optimally to minimize the largest gap between adjacent stations. The solution uses binary search on possible distances - for each potential maximum distance d, we calculate how many new stations would be needed to ensure no gap exceeds d. If we need more than k stations, d is too small; if we need fewer, d might be too large. The final answer should be precise to 6 decimal places.

#### Approach
Use binary search to find the minimum possible maximum distance. For each distance, calculate how many stations you'd need. Steps: 1. Apply binary search on the possible minimum distance between gas stations (from 0 to max distance between existing stations). 2. For each potential distance (mid), calculate how many new stations would be required. 3. To calculate required stations, iterate through adjacent stations and determine how many can be placed in between. 4. If required stations > k, we need a larger minimum distance (low = mid). 5. Otherwise, we can try for a smaller minimum distance (high = mid). 6. Continue binary search until precision requirement is met (diff = 1e-6). 7. The final high value represents the minimized maximum distance. 8. This approach ensures O(n log(maxDist/ε)) time complexity, where ε is the precision.

#### Default Input
```
Property = Value
arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
k = 9
```

#### Code
```java
public double minimiseMaxDistance(int[] arr, int k) {
    int n = arr.length;
    double low = 0;
    double high = 0;
    for (int i = 0; i < n - 1; i++) {
        high = Math.max(high, arr[i + 1] - arr[i]);
    }
    double diff = 1e-6;
    while (high - low > diff) {
        double mid = (low + high) / 2.0;
        int cnt = numberOfGasStationsRequired(mid, arr);
        if (cnt > k) {
            low = mid;
        } else {
            high = mid;
        }
    }
    return high;
}

private int numberOfGasStationsRequired(double dist, int[] arr) {
    int n = arr.length;
    int cnt = 0;
    for (int i = 1; i < n; i++) {
        int numberInBetween = (int) ((arr[i] - arr[i - 1]) / dist);
        if ((arr[i] - arr[i - 1]) == (dist * numberInBetween)) {
            numberInBetween--;
        }
        cnt += numberInBetween;
    }
    return cnt;
}
```

### Largest Subarray Sum Minimized
#### Description
Split an array into k continuous subarrays so the largest subarray sum is as small as possible. It's like dividing work fairly so no one gets overloaded. For example, with array [7,2,5,10,8] and k=2, we can split it as [7,2,5] and [10,8] with sums 14 and 18, or as [7,2] and [5,10,8] with sums 9 and 23. The optimal split is [7,2,5] and [10,8] making the largest subarray sum 18. The solution uses binary search on possible maximum sums between the largest element (minimum possible) and the total sum (maximum possible) to find the minimum achievable maximum subarray sum.

#### Approach
Use binary search to find the minimum possible maximum subarray sum. For each potential maximum, check how many partitions you'd need. Steps: 1. Use binary search to find the minimum possible maximum subarray sum. 2. Initialize low pointer to the largest element in array (minimum possible sum of any subarray). 3. Initialize high pointer to sum of all elements (maximum possible subarray sum). 4. For each mid value, determine how many partitions would be needed to keep each subarray sum <= mid. 5. If partitions > k, low = mid + 1 (we need a larger subarray sum to reduce partitions). 6. If partitions <= k, high = mid - 1 (try to find smaller valid sum). 7. Return low as the answer (minimum possible maximum subarray sum). 8. The countPartitions helper greedily forms subarrays, ensuring each has sum <= maxSum. 9. This approach runs in O(n log(sum)) time, where sum is the total array sum.

#### Default Input
```
Property = Value
a = [7, 2, 5, 10, 8]
k = 2
```

#### Code
```java
public int largestSubarraySumMinimized(int[] a, int k) {
    int low = a[0];
    int high = 0;
    for (int i = 0; i < a.length; i++) {
        low = Math.max(low, a[i]);
        high += a[i];
    }
    while (low <= high) {
        int mid = (low + high) / 2;
        int partitions = countPartitions(a, mid);
        if (partitions > k) {
            low = mid + 1;
        } else {
            high = mid - 1;
        }
    }
    return low;
}

private int countPartitions(int[] a, int maxSum) {
    int n = a.length;
    int partitions = 1;
    long subarraySum = 0;
    for (int i = 0; i < n; i++) {
        if (subarraySum + a[i] <= maxSum) {
            subarraySum += a[i];
        } else {
            partitions++;
            subarraySum = a[i];
        }
    }
    return partitions;
}
```

## Multi-Array Problems

### Find Median of Two Sorted Arrays
#### Description
Find the median of two sorted arrays. The median is the middle value when you combine both arrays. For an even number of elements, it's the average of the two middle values. Think of it like finding the middle person when two lines merge. For example, with arrays [1, 3] and [2], the combined sorted array would be [1, 2, 3], and the median is 2. For arrays [1, 2] and [3, 4], the combined sorted array would be [1, 2, 3, 4], and the median is (2+3)/2 = 2.5. The efficient solution uses binary search on the smaller array to find the correct partition points in both arrays.

#### Approach
Use binary search on the smaller array to find where to split both arrays so everything on the left is smaller than everything on the right. Steps: 1. Always work with smaller array (swap if needed) for efficiency. 2. Use binary search on smaller array to find optimal partition point. 3. For each cut position in first array, calculate corresponding cut in second array. 4. Check if partition is valid: max(left half) ≤ min(right half) for both arrays. 5. If valid, calculate median based on total length (even or odd). 6. If left1 > right2, move cut in first array leftward. 7. If left2 > right1, move cut in first array rightward. 8. This approach achieves required O(log(min(n,m))) time complexity.

#### Default Input
```
Property = Value
nums1 = [1, 3]
nums2 = [2]
```

#### Code
```java
public double findMedian(int[] nums1, int[] nums2) {
    int n1 = nums1.length, n2 = nums2.length;
    if (n1 > n2) return findMedian(nums2, nums1);
    int low = 0, high = n1;
    while (low <= high) {
        int cut1 = (low + high) / 2;
        int cut2 = (n1 + n2 + 1) / 2 - cut1;
        int l1 = (cut1 == 0) ? Integer.MIN_VALUE : nums1[cut1 - 1];
        int l2 = (cut2 == 0) ? Integer.MIN_VALUE : nums2[cut2 - 1];
        int r1 = (cut1 == n1) ? Integer.MAX_VALUE : nums1[cut1];
        int r2 = (cut2 == n2) ? Integer.MAX_VALUE : nums2[cut2];
        if (l1 <= r2 && l2 <= r1) {
            if ((n1 + n2) % 2 == 0)
                return (Math.max(l1, l2) + Math.min(r1, r2)) / 2.0;
            else
                return Math.max(l1, l2);
        } else if (l1 > r2) {
            high = cut1 - 1;
        } else {
            low = cut1 + 1;
        }
    }
    return 0.0;
}
```

### Kth Element of Two Sorted Arrays
#### Description
Find the kth element in two merged sorted arrays without actually merging them. It's like finding the kth person in two merged lines without combining the lines. For example, with arrays a=[2,3,6,7,9] and b=[1,4,8,10], and k=5, if we merge these arrays we get [1,2,3,4,6,7,8,9,10], and the 5th element is 4. Instead of actually merging the arrays, we can use binary search to find the optimal partition points in both arrays such that we have exactly k elements to the left. The solution works by trying different cut points in the smaller array and calculating corresponding cuts in the larger array.

#### Approach
Use binary search on the smaller array to find where to cut both arrays so you have exactly k elements on the left. Steps: 1. Always work with smaller array (swap if needed) for efficiency. 2. Use binary search on smaller array to find optimal partition point. 3. Calculate corresponding partition in second array based on k. 4. For each cut in arrays, we have left1, right1, left2, right2 elements. 5. Check if partition is valid: max(left1, left2) <= min(right1, right2). 6. If valid, the kth element is max(left1, left2) since we have exactly k elements to the left. 7. If not valid and left1 > right2, move cut in first array leftward. 8. If left2 > right1, move cut in first array rightward. 9. This approach achieves O(log(min(m,n))) time complexity.

#### Default Input
```
Property = Value
a = [2, 3, 6, 7, 9]
b = [1, 4, 8, 10]
k = 5
```

#### Code
```java
public int kthElement(int[] a, int[] b, int k) {
    int m = a.length;
    int n = b.length;
    if (m > n) {
        return kthElement(b, a, k);
    }
    int left = k;
    int low = Math.max(0, k - n), high = Math.min(k, m);
    while (low <= high) {
        int mid1 = (low + high) >> 1;
        int mid2 = left - mid1;
        int l1 = (mid1 > 0) ? a[mid1 - 1] : Integer.MIN_VALUE;
        int l2 = (mid2 > 0) ? b[mid2 - 1] : Integer.MIN_VALUE;
        int r1 = (mid1 < m) ? a[mid1] : Integer.MAX_VALUE;
        int r2 = (mid2 < n) ? b[mid2] : Integer.MAX_VALUE;
        if (l1 <= r2 && l2 <= r1) {
            return Math.max(l1, l2);
        } else if (l1 > r2) {
            high = mid1 - 1;
        } else {
            low = mid1 + 1;
        }
    }
    return -1;
}
```

## Matrix & 2D Searches

### Search in 2D Matrix (Flattened)
#### Description
Search for a target in a 2D matrix where each row is sorted and each row starts higher than the previous row ends. This special property lets you treat the whole matrix as one big sorted array. For example, in the matrix [[1, 3, 5, 7], [10, 11, 16, 20], [23, 30, 34, 60]], we can visualize it as [1, 3, 5, 7, 10, 11, 16, 20, 23, 30, 34, 60]. To search for target 3, we would use binary search on this virtual flattened array, but calculate the actual row and column positions on the fly without actually creating the 1D array.

#### Approach
Treat the matrix as a flattened sorted array and use binary search. Convert 1D indices to 2D coordinates on the fly. Steps: 1. Matrix is sorted row-wise with each row greater than previous row. 2. This allows treating entire matrix as a single sorted array. 3. Use binary search on indices from 0 to (n*m-1). 4. For each mid index, convert to 2D coordinates: row = mid/m, col = mid%m. 5. Compare matrix[row][col] with target and search left/right accordingly. 6. This virtual flattening maintains O(log(n*m)) time complexity. 7. No need to actually create a 1D array - just calculate positions. 8. This approach works because matrix follows strict sorting property.

#### Default Input
```
Property = Value
mat = _complex array_
target = 3
```

#### Code
```java
public boolean searchMatrix(int[][] mat, int target) {
    int n = mat.length;
    int m = mat[0].length;
    int low = 0, high = n * m - 1;
    while (low <= high) {
        int mid = (low + high) / 2;
        int row = mid / m;
        int col = mid % m;
        if (mat[row][col] == target) return true;
        else if (mat[row][col] < target) low = mid + 1;
        else high = mid - 1;
    }
    return false;
}
```

### Search in 2D Matrix (Staircase)
#### Description
Search for a target in a 2D matrix where each row and column is sorted separately. Unlike the previous problem, rows don't need to start higher than previous rows. For example, in the matrix [[1, 4, 7, 11], [2, 5, 8, 12], [3, 6, 9, 16], [10, 13, 14, 17]], to find target 5, we can use the 'staircase search' approach. Starting from the top-right corner (value 11), we move left if the current value is greater than the target, and down if it's smaller, efficiently eliminating portions of the matrix until we find the target or determine it doesn't exist.

#### Approach
Start from top-right corner and move like going down stairs - left if too big, down if too small. Steps: 1. Unlike previous problem, this matrix is only sorted by rows and columns separately. 2. Use staircase search starting from top-right corner (row=0, col=m-1). 3. Compare current element with target: if equal, return true. 4. If current < target, move down (increment row). 5. If current > target, move left (decrement column). 6. Continue until either finding target or going out of bounds. 7. This approach works in O(n+m) time complexity. 8. Starting from bottom-left would work equally well with reversed movements.

#### Default Input
```
Property = Value
matrix = _complex array_
target = 5
```

#### Code
```java
public boolean searchMatrix2D(int[][] matrix, int target) {
    int n = matrix.length;
    int m = matrix[0].length;
    int row = 0, col = m - 1;
    while (row < n && col >= 0) {
        if (matrix[row][col] == target) return true;
        else if (matrix[row][col] < target) row++;
        else col--;
    }
    return false;
}
```

### Row with Maximum 1s
#### Description
Find the row with the most 1s in a binary matrix where each row is sorted (all 0s before all 1s). It's like finding which row has the most filled seats. For example, in matrix [[0,1,1,1], [0,0,1,1], [1,1,1,1], [0,0,0,0]], row 2 has the maximum number of 1s (4 ones). We can efficiently solve this using binary search since each row is sorted - for each row, finding the first occurrence of 1 using binary search gives us the count of 1s as (row length - first occurrence). In the example, row 2 has first 1 at index 0, so it has 4-0=4 ones.

#### Approach
For each row, find where the 1s start using binary search, then count how many 1s there are. Track the row with the most. Steps: 1. Rows are sorted with 0s followed by 1s, which enables binary search. 2. For each row, find first occurrence of 1 using lower bound. 3. Number of 1s in row = (row length - first occurrence of 1). 4. Track row with maximum count of 1s and its index. 5. Return index of row with most 1s (-1 if no 1s exist). 6. This approach is O(n log m) where n is number of rows and m is number of columns. 7. Could be optimized to O(n+m) using staircase search, but binary search is simpler.

#### Default Input
```
Property = Value
mat = _complex array_
```

#### Code
```java
public int rowWithMax1s(int[][] mat) {
    int n = mat.length;
    int m = mat[0].length;
    int cnt_max = 0;
    int index = -1;
    for (int i = 0; i < n; i++) {
        int cnt_ones = m - lowerBound1(mat[i], m, 1);
        if (cnt_ones > cnt_max) {
            cnt_max = cnt_ones;
            index = i;
        }
    }
    return index;
}

private int lowerBound1(int[] arr, int n, int x) {
    int low = 0, high = n - 1;
    int ans = n;
    while (low <= high) {
        int mid = (low + high) / 2;
        if (arr[mid] >= x) {
            ans = mid;
            high = mid - 1;
        } else {
            low = mid + 1;
        }
    }
    return ans;
}
```

