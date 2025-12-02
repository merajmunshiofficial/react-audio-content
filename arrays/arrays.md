# Arrays Developer Handbook (Mindmap Structured)

## 1. Extrema and Subarray Metrics

## Algorithm 1 — Find Max Consecutive Ones

### Description
You have a list of zeros and ones. Your job is to find the longest streak of ones. Think of it like counting how many heads you get in a row when flipping a coin. Every time you see a zero, your streak breaks and you start counting from zero again. Example: For array [1,1,0,1,1,1], the output should be 3 because there are three consecutive 1s at the end.

### Approach
Track two counters - one for your current streak and one for your best streak ever. Reset the current counter when you hit a zero. Here's how: 1. Use two variables: current count and maximum count to track consecutive 1s. 2. Initialize both counters to 0. 3. Iterate through array: if current element is 1, increment current count. 4. Update maximum count if current count exceeds it. 5. If current element is 0, reset current count to 0 (break the sequence). 6. Return the maximum count found during iteration.

### Default Input
```
Property = Value
nums = [1, 1, 0, 1, 1, 1]
```

### Code
```java
public int findMaxConsecutiveOnes(int[] nums) {
    int cnt = 0;
    int maxi = 0;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] == 1) {
            cnt++;
            maxi = Math.max(maxi, cnt);
        } else {
            cnt = 0;
        }
    }
    return maxi;
}
```


## Algorithm 3 — Largest Element

### Description
Find the biggest number in an unsorted list. It's like finding the tallest person in a crowd - you just look at everyone and remember who's tallest. Example: In array [2,3,1,4,5], the output should be 5. For an empty array, the behavior should be defined (e.g., throw an exception or return Integer.MIN_VALUE).

### Approach
Start with the first element as your maximum, then compare every other element and update your maximum whenever you find something bigger. Steps: 1. Initialize maximum value with first element of array. 2. Iterate through remaining elements starting from index 1. 3. For each element, compare it with current maximum. 4. If current element is greater than maximum, update maximum. 5. Continue until all elements are processed. 6. Return the maximum value found.

### Default Input
```
Property = Value
nums = [2, 3, 1, 4, 5]
```

### Code
```java
public int largestElement(int[] nums) {
    int max = nums[0];
    for (int i = 1; i < nums.length; i++) {
        if (nums[i] > max) {
            max = nums[i];
        }
    }
    return max;
}
```


## Algorithm 4 — Second Largest Element

### Description
Find the second biggest number in a list. It's trickier than finding the largest because you need to track both the biggest and second biggest. Also, if the largest number appears multiple times, you need to find a number that's actually different from the largest. Example: In array [2,3,1,4,5], the output should be 4 since 5 is the largest. Handle edge cases: if array has less than 2 elements, return -1. If all elements are equal, there is no second largest, return -1.

### Approach
Keep track of both largest and second largest, and make sure the second largest is actually different from the largest (not a duplicate). Steps: 1. Handle edge case: return -1 if array has less than 2 elements. 2. Initialize largest and secondLargest to Integer.MIN_VALUE. 3. For each element: if it's greater than largest, update secondLargest to largest and largest to current. 4. Else if it's greater than secondLargest AND not equal to largest, update secondLargest. 5. This ensures we don't count duplicates of largest as second largest. 6. Return secondLargest if valid (not MIN_VALUE), else -1.

### Default Input
```
Property = Value
nums = [2, 3, 1, 4, 5]
```

### Code
```java
public int secondLargestElement(int[] nums) {
    if (nums.length < 2) {
        return -1;
    }
    int largest = Integer.MIN_VALUE;
    int secondLargest = Integer.MIN_VALUE;
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] > largest) {
            secondLargest = largest;
            largest = nums[i];
        } else if (nums[i] > secondLargest && nums[i] != largest) {
            secondLargest = nums[i];
        }
    }
    return secondLargest == Integer.MIN_VALUE ? -1 : secondLargest;
}
```


## Algorithm 15 — Max Subarray

### Description
Find the contiguous subarray (a consecutive sequence of elements) that has the largest sum. This is solved by Kadane's algorithm, which is brilliant because it realizes: if your running sum becomes negative, you should start fresh. A negative sum will only make future sums worse. Example: For array [-2,1,-3,4,-1,2,1,-5,4], the maximum subarray sum is 6 from subarray [4,-1,2,1]. Time complexity O(n), space O(1). Handle edge cases: empty array, all negative numbers, all positive numbers.

### Approach
Kadane's algorithm: keep a running sum, reset to zero when it becomes negative, and always track the maximum sum seen so far. Steps: 1. Use Kadane's Algorithm to find maximum subarray sum in O(n) time. 2. Initialize two variables: maximum sum (maxi) to minimum value, current sum to 0. 3. Iterate through array, adding each element to current sum. 4. Update maximum sum if current sum exceeds it. 5. If current sum becomes negative, reset it to 0 (discard current subarray). 6. This handles all cases: all positive, all negative, and mixed elements. 7. For all negative arrays, maximum will be the largest single element.

### Default Input
```
Property = Value
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
```

### Code
```java
public int maxSubArray(int[] nums) {
    long maxi = Long.MIN_VALUE;
    long sum = 0;
    for (int i = 0; i < nums.length; i++) {
        sum += nums[i];
        if (sum > maxi) {
            maxi = sum;
        }
        if (sum < 0) {
            sum = 0;
        }
    }
    return (int) maxi;
}
```


## Algorithm 16 — Leaders in Array

### Description
A leader is an element that's greater than all elements to its right. Find all leaders. The rightmost element is always a leader (nothing is to its right). Then work backwards, keeping track of the maximum you've seen. Example: In array [16,17,4,3,5,2], leaders are [17,5,2] because: 17 > all elements to its right, 5 > [2], and 2 is last element. Time complexity O(n), space complexity O(1) excluding output array. Handle empty array and single element array.

### Approach
Start from the right (last element is always a leader), work backwards, and track the maximum element seen - anyone greater than this maximum is a leader. Steps: 1. A leader is an element greater than all elements to its right. 2. Start from the rightmost element (always a leader) and add it to result. 3. Traverse array from right to left while tracking maximum element seen. 4. For each element, compare with current maximum. 5. If current element > maximum, it's a leader - add to result and update maximum. 6. Since we collected leaders right-to-left, reverse the result for correct order. 7. This ensures O(n) time complexity with a single pass (plus reversal).

### Default Input
```
Property = Value
nums = [16, 17, 4, 3, 5, 2]
```

### Code
```java
public int[] leaders(int[] nums) {
    ArrayList<Integer> ans = new ArrayList<>();
    if (nums.length == 0) {
        return nums;
    }
    int max = nums[nums.length - 1];
    ans.add(nums[nums.length - 1]);
    for (int i = nums.length - 2; i >= 0; i--) {
        if (nums[i] > max) {
            ans.add(nums[i]);
            max = nums[i];
        }
    }
    int[] result = new int[ans.size()];
    for (int i = ans.size() - 1; i >= 0; i--) {
        result[ans.size() - 1 - i] = ans.get(i);
    }
    return result;
}
```


## Algorithm 21 — Max Product Subarray

### Description
Find the contiguous subarray with the maximum product. This is trickier than maximum sum because multiplying by a negative number flips the sign. A very negative product can become very positive when multiplied by another negative. Example: For array [2,3,-2,4], maximum product is 6 from subarray [2,3]. Time complexity O(n), space complexity O(1). Handle edge cases: empty array, all zeros, all negative numbers.

### Approach
Track both maximum and minimum products at each step, because a minimum (negative) product can become the maximum when multiplied by a negative number. Steps: 1. Unlike max sum, max product needs to track both maximum and minimum products. 2. This is because a negative number can make a minimum product become maximum when multiplied. 3. Initialize both prod1 (max) and prod2 (min) to the first array element. 4. For each element, calculate three possible products: element itself, max*element, min*element. 5. Update max as largest of the three and min as smallest of the three. 6. Keep track of overall maximum product seen so far. 7. This handles positive, negative, and zero values effectively in O(n) time.

### Default Input
```
Property = Value
nums = [2, 3, -2, 4]
```

### Code
```java
public int maxProduct(int[] nums) {
    int prod1 = nums[0], prod2 = nums[0], result = nums[0];
    for (int i = 1; i < nums.length; i++) {
        int temp = Math.max(nums[i], Math.max(prod1 * nums[i], prod2 * nums[i]));
        prod2 = Math.min(nums[i], Math.min(prod1 * nums[i], prod2 * nums[i]));
        prod1 = temp;
        result = Math.max(result, prod1);
    }
    return result;
}
```


## 2. Searching and Uniqueness

## Algorithm 2 — Single Number

### Description
In a list where every number appears exactly twice except one number that appears only once, find that unique number. Think of it like a dance party where everyone has a partner, except one person. If you pair everyone up and they leave together, only the person without a partner remains. Example: In array [4,1,2,1,2], 4 appears once while all other elements (1 and 2) appear twice. The solution should have O(1) space complexity.

### Approach
XOR all numbers together - pairs cancel out to zero, leaving only the unique number. Here's how: 1. Utilize XOR operation properties: a XOR a = 0, a XOR 0 = a. 2. Initialize result variable to 0. 3. XOR all elements in the array with the result. 4. All elements appearing twice will cancel out (become 0). 5. Only the single element will remain since it has no pair to cancel with. 6. Return the final XOR result which is the unique element.

### Default Input
```
Property = Value
nums = [4, 1, 2, 1, 2]
```

### Code
```java
public int singleNumber(int[] nums) {
    int xorr = 0;
    for (int num : nums) {
        xorr ^= num;
    }
    return xorr;
}
```


## Algorithm 6 — Find Missing and Repeating Numbers

### Description
You have a list of numbers from 1 to n, but one number is missing and one number appears twice. You need to find both. It's like having a classroom where one student is absent and another student is counted twice. Example: For array [4,3,6,2,1,1], the output should be [5,1] where 5 is missing and 1 appears twice. Solution should have O(1) extra space complexity. Numbers range from 1 to n (inclusive).

### Approach
Use XOR to separate the missing and repeating numbers by finding a bit that differs between them, then group numbers based on that bit. Steps: 1. Use XOR properties to separate the missing and repeating numbers. 2. XOR all array elements with numbers 1 to n to get XOR of missing and repeating numbers. 3. Find rightmost set bit in this XOR to differentiate the two numbers. 4. Separate all numbers into two groups based on this bit position. 5. XOR within each group to isolate the missing and repeating numbers. 6. Verify which is missing vs repeating by counting occurrences in original array.

### Default Input
```
Property = Value
nums = [4, 3, 6, 2, 1, 1]
```

### Code
```java
public int[] findMissingRepeatingNumbers(int[] nums) {
    int n = nums.length;
    int xr = 0;
    for (int i = 0; i < n; i++) {
        xr = xr ^ nums[i];
        xr = xr ^ (i + 1);
    }
    int number = (xr & ~(xr - 1));
    int zero = 0;
    int one = 0;
    for (int i = 0; i < n; i++) {
        if ((nums[i] & number) != 0) {
            one = one ^ nums[i];
        } else {
            zero = zero ^ nums[i];
        }
    }
    for (int i = 1; i <= n; i++) {
        if ((i & number) != 0) {
            one = one ^ i;
        } else {
            zero = zero ^ i;
        }
    }
    int cnt = 0;
    for (int i = 0; i < n; i++) {
        if (nums[i] == zero) {
            cnt++;
        }
    }
    if (cnt == 2) {
        return new int[] {zero, one};
    }
    return new int[] {one, zero};
}
```


## Algorithm 10 — Linear Search

### Description
Look through an unsorted list from start to finish, checking each element until you find what you're looking for. It's the simplest search method - like looking for your keys by checking every room in your house one by one. Example: For array [2,4,6,8,10] and target=6, return index 2 (0-based indexing). If target is not found, return -1. Time complexity is O(n) where n is array length. Handle edge cases: empty array, target not present.

### Approach
Check each element sequentially until you find a match or reach the end - simple but works on any array. Steps: 1. Use a simple sequential search through array elements. 2. For each element, compare it with the target value. 3. If a match is found, immediately return the index of that element. 4. If we reach the end of array without finding the target, return -1. 5. Time complexity is O(n) in worst case, where n is array length. 6. This approach works on any array regardless of sorting.

### Default Input
```
Property = Value
nums = [2, 4, 6, 8, 10]
target = 6
```

### Code
```java
public int linearSearch(int[] nums, int target) {
    for (int i = 0; i < nums.length; i++) {
        if (nums[i] == target) {
            return i;
        }
    }
    return -1;
}
```


## Algorithm 19 — Missing Number

### Description
You have numbers from 0 to n, but one is missing. Find which one. The clever XOR trick works here: XOR all numbers from 0 to n, XOR all numbers in the array, and the result is the missing number because everything else cancels out. Example: For array [3,0,1], n=3 and missing number is 2. Solution should have O(1) extra space. Handle edge cases: missing first (0) or last (n) number.

### Approach
XOR all numbers from 0 to n with all numbers in the array - the missing number is the result since all present numbers cancel out. Steps: 1. Use XOR properties to find the missing number in one pass. 2. XOR all numbers from 1 to n to get xor1. 3. XOR all elements in the array to get xor2. 4. The XOR of xor1 and xor2 gives the missing number. 5. This works because a⊕a=0 and a⊕0=a, so all numbers present in both cancel out. 6. Only the missing number remains after final XOR operation. 7. This solution has O(n) time complexity and O(1) space complexity.

### Default Input
```
Property = Value
nums = [3, 0, 1]
```

### Code
```java
public int missingNumber(int[] nums) {
    int xor1 = 0, xor2 = 0;
    for (int i = 0; i < nums.length; i++) {
        xor1 = xor1 ^ (i + 1);
        xor2 = xor2 ^ nums[i];
    }
    return (xor1 ^ xor2);
}
```


## 3. Majority Finding (Voting)

## Algorithm 11 — Majority Element

### Description
Find the number that appears more than half the time in a list. It's like finding the most popular candidate in an election where someone must have over 50% of the votes. Example: In array [3,2,3], 3 appears twice which is more than 3/2=1.5 times, so 3 is the majority element. If no majority element exists, return -1. Solution should have O(1) extra space complexity. Boyer-Moore Voting Algorithm can solve this optimally.

### Approach
Use Boyer-Moore voting algorithm - maintain a candidate and count, increment for matches and decrement for mismatches, then verify the candidate actually appears more than n/2 times. Steps: 1. Use Boyer-Moore Voting Algorithm to efficiently find potential majority element. 2. Maintain two variables: count and candidate element. 3. For each element: if count=0, set current element as candidate and count=1. 4. If current element matches candidate, increment count; otherwise decrement count. 5. After first pass, candidate is the potential majority element. 6. Verify with a second pass by counting candidate occurrences to ensure > n/2. 7. This algorithm works in O(n) time with O(1) space complexity.

### Default Input
```
Property = Value
nums = [3, 2, 3]
```

### Code
```java
public int majorityElement(int[] nums) {
    int n = nums.length;
    int cnt = 0;
    int el = 0;
    for (int i = 0; i < n; i++) {
        if (cnt == 0) {
            cnt = 1;
            el = nums[i];
        } else if (el == nums[i]) {
            cnt++;
        } else {
            cnt--;
        }
    }
    int cnt1 = 0;
    for (int i = 0; i < n; i++) {
        if (nums[i] == el) {
            cnt1++;
        }
    }
    if (cnt1 > (n / 2)) {
        return el;
    }
    return -1;
}
```


## Algorithm 12 — Majority Element II

### Description
Find all numbers that appear more than one-third of the time. Unlike the previous problem where only one majority can exist, here you can have at most two such numbers. It's like finding all candidates who got more than 33% of votes. Example: In array [1,1,1,3,3,2,2,2], both 1 and 2 appear 3 times which is more than 8/3≈2.67 times. Return elements in any order. Solution should have O(1) extra space complexity.

### Approach
Extend Boyer-Moore to track two candidates simultaneously, decrementing both when a third candidate appears, then verify both actually appear more than n/3 times. Steps: 1. Use extended Boyer-Moore Voting Algorithm to find up to two potential majority elements. 2. Maintain two candidate elements and their respective counts. 3. For each number, increment count if it matches a candidate. 4. If a count reaches 0, replace that candidate with current number. 5. If number doesn't match either candidate and both counts are positive, decrement both counts. 6. After first pass, verify both candidates by counting their occurrences. 7. Only include candidates that appear more than n/3 times in result array.

### Default Input
```
Property = Value
nums = [1, 1, 1, 3, 3, 2, 2, 2]
```

### Code
```java
public int[] majorityElementTwo(int[] nums) {
    int n = nums.length;
    int count1 = 0, count2 = 0, candidate1 = 0, candidate2 = 1;
    for (int num : nums) {
        if (num == candidate1) {
            count1++;
        } else if (num == candidate2) {
            count2++;
        } else if (count1 == 0) {
            candidate1 = num;
            count1 = 1;
        } else if (count2 == 0) {
            candidate2 = num;
            count2 = 1;
        } else {
            count1--;
            count2--;
        }
    }
    count1 = 0;
    count2 = 0;
    for (int num : nums) {
        if (num == candidate1) count1++;
        else if (num == candidate2) count2++;
    }
    List<Integer> result = new ArrayList<>();
    if (count1 > n / 3) result.add(candidate1);
    if (count2 > n / 3) result.add(candidate2);
    return result.stream().mapToInt(i -> i).toArray();
}
```


## 4. Manipulation and Rearrangement

## Algorithm 7 — Move Zeroes

### Description
Move all zeros to the end of the array while keeping all non-zero numbers in their original order. It's like organizing a line where you want all the empty spots (zeros) at the back, but everyone else stays in the same relative position. Example: For array [0,1,0,3,12], after moving zeros the array should be [1,3,12,0,0]. The solution must operate in-place with O(1) extra space. Handle edge cases like empty array or array with no zeros.

### Approach
Find the first zero, then swap any non-zero numbers you encounter with that zero position, moving your zero pointer forward each time. Steps: 1. Find the position of the first zero in the array and mark it with pointer j. 2. If no zeros are found, return the original array (nothing to move). 3. For all elements after the first zero, check if current element is non-zero. 4. If a non-zero element is found, swap it with the element at pointer j. 5. Increment j to the next potential zero position after the swap. 6. This maintains relative order of non-zero elements while moving zeros to the end.

### Default Input
```
Property = Value
nums = [0, 1, 0, 3, 12]
```

### Code
```java
public int[] moveZeroes(int[] nums) {
    int j = -1;
    int n = nums.length;
    for (int i = 0; i < n; i++) {
        if (nums[i] == 0) {
            j = i;
            break;
        }
    }
    if (j == -1) return nums;
    for (int i = j + 1; i < n; i++) {
        if (nums[i] != 0) {
            int temp = nums[i];
            nums[i] = nums[j];
            nums[j] = temp;
            j++;
        }
    }
    return nums;
}
```


## Algorithm 8 — Remove Duplicates

### Description
In a sorted list, remove duplicate numbers and tell me how many unique numbers remain. The first part of your list should contain all unique numbers in order. It's like cleaning up a sorted list of names where some names appear multiple times. Example: For array [1,1,2,2,3,4,4], after removing duplicates it becomes [1,2,3,4,_,_,_] and returns 4. Must modify input array in-place with O(1) extra memory.

### Approach
Use two pointers - one tracks the last unique element, the other scans ahead. When you find a new unique element, place it right after the last unique one. Steps: 1. Handle edge case: return 0 if array is empty. 2. Use two pointers: i (points to last unique element) and j (scans through array). 3. Start i at 0 and j at 1 since first element is always unique. 4. Iterate j through array, comparing each element with current unique element at i. 5. If nums[j] is different from nums[i], increment i and set nums[i] to nums[j]. 6. This effectively overwrites duplicates with the next unique element. 7. Return i+1 as the count of unique elements (0-indexed).

### Default Input
```
Property = Value
nums = [1, 1, 2, 2, 3, 4, 4]
```

### Code
```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) {
        return 0;
    }
    int i = 0;
    for (int j = 1; j < nums.length; j++) {
        if (nums[i] != nums[j]) {
            i++;
            nums[i] = nums[j];
        }
    }
    return i + 1;
}
```


## Algorithm 9 — Rotate Array

### Description
Shift all elements in an array to the left by k positions. It's like taking a deck of cards and moving the top k cards to the bottom. The array wraps around - elements that go off the left edge appear on the right. Example: For array [1,2,3,4,5,6,7] and k=2, after rotation array becomes [3,4,5,6,7,1,2]. If k > array length, take k modulo array length. Must operate in-place with O(1) extra space. Handle edge cases: empty array, k=0, k=array length.

### Approach
Use the reversal trick: reverse the first k elements, reverse the rest, then reverse the entire array to rotate efficiently. Steps: 1. Handle k larger than array length by taking k modulo n. 2. Use the reversal algorithm which rotates array in three steps: a) Reverse the first k elements (0 to k-1), b) Reverse the remaining elements (k to n-1), c) Reverse the entire array (0 to n-1). 3. This efficiently rotates the array with O(n) time and O(1) space complexity. 4. The algorithm can be visualized as: [1,2,3,4,5,6,7] → [2,1,7,6,5,4,3] → [3,4,5,6,7,1,2].

### Default Input
```
Property = Value
k = 2
nums = [1, 2, 3, 4, 5, 6, 7]
```

### Code
```java
public int[] rotateArray(int[] nums, int k) {
    int n = nums.length;
    k = k % n;
    reverseArray(nums, 0, k - 1);
    reverseArray(nums, k, n - 1);
    reverseArray(nums, 0, n - 1);
    return nums;
}
```


## Algorithm 13 — Rotate Array By One

### Description
Shift all elements one position to the left, with the first element wrapping around to the end. It's like a single rotation of a circular list - everyone moves one seat left, and the person at the front goes to the back. Example: For array [1,2,3,4,5], after one left rotation it becomes [2,3,4,5,1]. Must operate in-place with O(1) extra space. Handle edge cases: empty array, single element array.

### Approach
Save the first element, shift all others left by one position, then place the saved element at the end. Steps: 1. First save the initial element (nums[0]) in a temporary variable. 2. Shift all remaining elements one position to the left. 3. This is done by assigning nums[i] to nums[i-1] for all i from 1 to n-1. 4. After shifting, place the stored first element at the end of the array. 5. This maintains the order of all elements except the first, which moves to the end. 6. Time complexity is O(n) and space complexity is O(1).

### Default Input
```
Property = Value
nums = [1, 2, 3, 4, 5]
```

### Code
```java
public int[] rotateArrayByOne(int[] nums) {
    int temp = nums[0];
    for (int i = 1; i < nums.length; i++) {
        nums[i - 1] = nums[i];
    }
    nums[nums.length - 1] = temp;
    return nums;
}
```


## Algorithm 14 — Sort Zero One Two

### Description
Sort an array containing only 0s, 1s, and 2s in a single pass. This is called the Dutch National Flag problem. You use three pointers to separate the array into three sections: zeros on the left, ones in the middle, twos on the right. Example: For array [2,0,2,1,1,0], after sorting it becomes [0,0,1,1,2,2]. Must sort in one pass with O(1) extra space. Handle edge cases: empty array, array with only one or two distinct values.

### Approach
Use three pointers (low, mid, high) to partition the array into three sections in a single pass - the Dutch National Flag algorithm. Steps: 1. Use Dutch National Flag algorithm with three pointers: low, mid, and high. 2. Maintain three sections: 0s (0 to low-1), 1s (low to mid-1), and 2s (high+1 to end). 3. The middle section (mid to high) contains elements still to be processed. 4. If current element (mid) is 0: swap with low, increment both low and mid. 5. If current element is 1: just increment mid (already in correct position). 6. If current element is 2: swap with high, decrement high (don't move mid yet). 7. Continue until mid crosses high, ensuring single-pass O(n) sorting.

### Default Input
```
Property = Value
nums = [2, 0, 2, 1, 1, 0]
```

### Code
```java
public int[] sortZeroOneTwo(int[] nums) {
    int low = 0, mid = 0, high = nums.length - 1;
    while (mid <= high) {
        if (nums[mid] == 0) {
            int temp = nums[low];
            nums[low] = nums[mid];
            nums[mid] = temp;
            low++;
            mid++;
        } else if (nums[mid] == 1) {
            mid++;
        } else {
            int temp = nums[mid];
            nums[mid] = nums[high];
            nums[high] = temp;
            high--;
        }
    }
    return nums;
}
```


## Algorithm 25 — Rearrange Array Alternately

### Description
Rearrange an array so positive and negative numbers alternate, with positives at even indices (0, 2, 4...) and negatives at odd indices (1, 3, 5...). Keep the relative order of positives and negatives separate. Example: For array [3,1,-2,-5,2,-4], output is [3,-2,1,-5,2,-4]. If counts unequal, extra numbers appear at end. Time complexity O(n), space complexity O(n). Handle edge cases: all positive/negative numbers, empty array, single element.

### Approach
Use two separate indices (one for even positions, one for odd positions) and place each element in the appropriate position based on its sign, incrementing the corresponding index by 2. Steps: 1. Create a new array to store the rearranged elements. 2. Use two indices: posIndex starting at 0 for positive numbers, negIndex starting at 1 for negative. 3. Iterate through original array, placing each element in appropriate position. 4. If current element is negative, place at negIndex and increment by 2. 5. If current element is positive (or zero), place at posIndex and increment by 2. 6. This ensures positive and negative numbers alternate while maintaining relative order. 7. The approach has O(n) time complexity and O(n) space complexity.

### Default Input
```
Property = Value
nums = [3, 1, -2, -5, 2, -4]
```

### Code
```java
public int[] rearrangeArray(int[] nums) {
    int n = nums.length;
    int[] ans = new int[n];
    int posIndex = 0, negIndex = 1;
    for (int i = 0; i < n; i++) {
        if (nums[i] < 0) {
            ans[negIndex] = nums[i];
            negIndex += 2;
        } else {
            ans[posIndex] = nums[i];
            posIndex += 2;
        }
    }
    return ans;
}
```


## 5. K-Sum and Pair Problems

## Algorithm 5 — Four Sum

### Description
Find all unique groups of four numbers that add up to a target value. It's like finding four friends whose ages add up to exactly 100. You need to check all possible combinations, but skip duplicates to avoid counting the same group twice. Example: For array [1,0,-1,0,2,-2] and target=0, the output should be [[-2,-1,1,2], [-2,0,0,2], [-1,0,0,1]] where each quadruplet sums to 0. Handle edge cases like empty array or array with less than 4 elements.

### Approach
Sort first, then use nested loops with two pointers to find quadruplets efficiently while skipping duplicates at each level. Steps: 1. Sort array first to enable systematic duplicate skipping and efficient search. 2. Use nested loops: fix first two elements (i, j), then use two pointers for remaining two. 3. Skip duplicates at each level to avoid repeated quadruplets. 4. For each (i,j) pair, use two pointers (k from j+1, l from end) to find pairs that complete target sum. 5. If sum equals target, add quadruplet and move both pointers while skipping duplicates. 6. If sum < target move left pointer right, if sum > target move right pointer left.

### Default Input
```
Property = Value
nums = [1, 0, -1, 0, 2, -2]
target = 0
```

### Code
```java
public List<List<Integer>> fourSum(int[] nums, int target) {
    List<List<Integer>> ans = new ArrayList<>();
    int n = nums.length;
    Arrays.sort(nums);
    for (int i = 0; i < n; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        for (int j = i + 1; j < n; j++) {
            if (j > i + 1 && nums[j] == nums[j - 1]) continue;
            int k = j + 1, l = n - 1;
            while (k < l) {
                long sum = (long) nums[i] + nums[j] + nums[k] + nums[l];
                if (sum == target) {
                    ans.add(Arrays.asList(nums[i], nums[j], nums[k], nums[l]));
                    k++; l--;
                    while (k < l && nums[k] == nums[k - 1]) k++;
                    while (k < l && nums[l] == nums[l + 1]) l--;
                } else if (sum < target) {
                    k++;
                } else {
                    l--;
                }
            }
        }
    }
    return ans;
}
```


## Algorithm 23 — Three Sum

### Description
Find all unique triplets that add up to zero. Sort the array first, then for each element, use two pointers to find pairs that complete the sum. Skip duplicates to avoid counting the same triplet multiple times. Example: For array [-1,0,1,2,-1,-4], output is [[-1,-1,2],[-1,0,1]] representing unique triplets summing to zero. Time complexity O(n²), space complexity O(1) excluding output. Handle duplicates and edge cases: empty array, less than 3 elements.

### Approach
Sort first, then for each fixed element, use two pointers to find pairs that sum to the negative of that element, skipping duplicates at each level. Steps: 1. Sort the array first to handle duplicates and enable two-pointer approach. 2. Iterate through array, fixing first element of potential triplet at each step. 3. Skip duplicate first elements to avoid duplicate triplets. 4. For each first element, use two pointers (j and k) for remaining elements. 5. If sum < 0, increment j to increase sum; if sum > 0, decrement k to decrease sum. 6. When sum = 0, add triplet to result and move both pointers. 7. Skip duplicate elements for j and k to avoid duplicate triplets. 8. This solution has O(n²) time complexity after sorting (O(n log n)).

### Default Input
```
Property = Value
nums = [-1, 0, 1, 2, -1, -4]
```

### Code
```java
public List<List<Integer>> threeSum(int[] nums) {
    List<List<Integer>> ans = new ArrayList<>();
    int n = nums.length;
    Arrays.sort(nums);
    for (int i = 0; i < n; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        int j = i + 1, k = n - 1;
        while (j < k) {
            int sum = nums[i] + nums[j] + nums[k];
            if (sum < 0) {
                j++;
            } else if (sum > 0) {
                k--;
            } else {
                ans.add(Arrays.asList(nums[i], nums[j], nums[k]));
                j++; k--;
                while (j < k && nums[j] == nums[j - 1]) j++;
                while (j < k && nums[k] == nums[k + 1]) k--;
            }
        }
    }
    return ans;
}
```


## Algorithm 24 — Two Sum

### Description
Find two numbers that add up to a target. Use a hash map to store numbers you've seen and their positions. For each new number, check if its complement (target - current number) exists in the map. Example: For array [2,7,11,15] and target=9, return [0,1] because nums[0]+nums[1]=2+7=9. Exactly one valid solution guaranteed. Return indices in any order. Handle edge cases: no solution (return [-1,-1]), array with less than 2 elements.

### Approach
One-pass solution using HashMap: for each element, check if (target - element) exists in the map; if not, add current element to map. Steps: 1. Use a HashMap to store element values and their indices. 2. For each element, calculate its complement (target - current element). 3. Check if complement exists in HashMap (from previous elements). 4. If found, return indices of current element and its complement. 5. If not found, add current element and its index to HashMap. 6. This one-pass approach finds the pair in O(n) time with O(n) space. 7. Unlike sorting + two pointers, this preserves original array indices.

### Default Input
```
Property = Value
nums = [2, 7, 11, 15]
target = 9
```

### Code
```java
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i };
        }
        map.put(nums[i], i);
    }
    return new int[] { -1, -1 };
}
```


## Algorithm 26 — Reverse Pairs

### Description
Count pairs (i, j) where i < j and the element at i is more than twice the element at j. Use a modified merge sort approach - while merging sorted halves, count how many elements in the right half satisfy the condition for each element in the left half. Example: For array [1,3,2,3,1], output is 2 because pairs are (3,1) and (3,1): nums[1]=3 > 2*nums[4]=2 and nums[3]=3 > 2*nums[4]=2. Time complexity O(n log n), space complexity O(n). Handle overflow cases by using long. Edge cases: empty array, no reverse pairs exist, all elements same.

### Approach
Use modified merge sort - during the merge step, count reverse pairs by leveraging the fact that both halves are sorted, giving O(n log n) time complexity. Steps: 1. Use a modified merge sort approach to efficiently count reverse pairs. 2. During merge sort, we divide array into halves until single elements. 3. While merging sorted halves, count reverse pairs before actual merging. 4. For each element in left half, find how many elements in right half satisfy condition. 5. Since both halves are sorted, we can do this efficiently. 6. Continue merge process as normal after counting pairs. 7. This approach has O(n log n) time complexity, same as merge sort.

### Default Input
```
Property = Value
nums = [1, 3, 2, 3, 1]
```

### Code
```java
public int reversePairs(int[] nums) {
    return reversePairsMergeSort(nums.clone(), 0, nums.length - 1);
}

private int reversePairsMergeSort(int[] arr, int low, int high) {
    int cnt = 0;
    if (low < high) {
        int mid = low + (high - low) / 2;
        cnt += reversePairsMergeSort(arr, low, mid);
        cnt += reversePairsMergeSort(arr, mid + 1, high);
        cnt += reversePairsCount(arr, low, mid, high);
        reversePairsMerge(arr, low, mid, high);
    }
    return cnt;
}

private int reversePairsCount(int[] arr, int low, int mid, int high) {
    int right = mid + 1, cnt = 0;
    for (int i = low; i <= mid; i++) {
        while (right <= high && arr[i] > 2L * arr[right]) right++;
        cnt += (right - (mid + 1));
    }
    return cnt;
}

private void reversePairsMerge(int[] arr, int low, int mid, int high) {
    List<Integer> temp = new ArrayList<>();
    int left = low, right = mid + 1;
    while (left <= mid && right <= high) {
        if (arr[left] <= arr[right]) {
            temp.add(arr[left++]);
        } else {
            temp.add(arr[right++]);
        }
    }
    while (left <= mid) temp.add(arr[left++]);
    while (right <= high) temp.add(arr[right++]);
    for (int i = low; i <= high; i++) arr[i] = temp.get(i - low);
}
```


## 6. Set Operations and 2D Structures

## Algorithm 17 — Intersection of Arrays

### Description
Find elements that appear in both arrays. It's like finding common friends between two people's friend lists. Each element should appear only once in the result, even if it appears multiple times in the input arrays. Example: For arrays [1,2,2,1] and [2,2], intersection is [2] as 2 is the only element present in both arrays. Order of elements in result can be arbitrary. Use HashSet for O(n+m) time complexity. Handle edge cases: empty arrays, no common elements.

### Approach
Use a HashSet to store elements from the first array, then check which elements from the second array exist in that set. Steps: 1. Use HashSet to efficiently handle duplicates and lookups. 2. First pass: add all unique elements from nums1 to a HashSet (set1). 3. Second pass: for each element in nums2, check if it exists in set1. 4. If found, add to resultSet (another HashSet for intersection results). 5. This approach handles duplicates by only including each value once. 6. Convert final resultSet to array for return value. 7. Time complexity is O(n+m) where n and m are lengths of input arrays.

### Default Input
```
Property = Value
nums1 = [1, 2, 2, 1]
nums2 = [2, 2]
```

### Code
```java
public int[] intersectionArray(int[] nums1, int[] nums2) {
    Set<Integer> set1 = new HashSet<>();
    for (int num : nums1) set1.add(num);
    Set<Integer> resultSet = new HashSet<>();
    for (int num : nums2) {
        if (set1.contains(num)) resultSet.add(num);
    }
    int[] result = new int[resultSet.size()];
    int i = 0;
    for (int num : resultSet) result[i++] = num;
    return result;
}
```


## Algorithm 18 — Union of Arrays

### Description
Combine both arrays and return all unique elements. It's like merging two guest lists for a party - you want everyone who's on either list, but no duplicates. Example: For arrays [1,2,2,1] and [2,2,3], union is [1,2,3] containing all unique elements from both arrays. Use TreeSet for sorted output or HashSet for unsorted. Time complexity O((n+m)log(n+m)) with TreeSet, O(n+m) with HashSet. Handle edge cases: empty arrays, arrays with all same elements.

### Approach
Add all elements from both arrays to a set (TreeSet for sorted, HashSet for faster), which automatically removes duplicates. Steps: 1. Use TreeSet to collect unique elements from both arrays in sorted order. 2. Add all elements from first array to the set, duplicates automatically removed. 3. Add all elements from second array to the same set. 4. The set now contains all unique elements from both arrays (the union). 5. Convert set to array for the result. 6. Using TreeSet gives us sorted output, but HashSet would be more efficient if order doesn't matter. 7. Time complexity is O((n+m)log(n+m)) due to TreeSet operations.

### Default Input
```
Property = Value
nums1 = [1, 2, 2, 1]
nums2 = [2, 2, 3]
```

### Code
```java
public int[] unionArray(int[] nums1, int[] nums2) {
    Set<Integer> set = new TreeSet<>();
    for (int num : nums1) set.add(num);
    for (int num : nums2) set.add(num);
    int[] result = new int[set.size()];
    int i = 0;
    for (int num : set) result[i++] = num;
    return result;
}
```


## Algorithm 20 — Generate Pascal's Triangle

### Description
Create a triangle where each number is the sum of the two numbers directly above it. The edges are always 1. It's a famous mathematical pattern that shows up in probability and combinatorics. Example: For n=5, output is:<br>    1<br>   1 1<br>  1 2 1<br> 1 3 3 1<br>1 4 6 4 1<br>Handle edge cases: n=0, n=1. Time complexity O(n²), space complexity O(n²).

### Approach
Each value can be computed using the formula: value = value * (row - position) / (position + 1), starting with 1 for each row. Steps: 1. Create a triangle of lists to store each row of Pascal's triangle. 2. For each row i from 0 to n-1, create a new list. 3. Each row starts with value 1, then compute remaining values using formula. 4. For each position j in row i, compute value using formula: val = val * (i-j) / (j+1). 5. This formula is derived from combinatorial mathematics: C(n,k) = C(n,k-1) * (n-k+1)/k. 6. Add each computed value to current row. 7. Add completed row to triangle and continue to next row.

### Default Input
```
Property = Value
n = 5
```

### Code
```java
public List<List<Integer>> generatePascalTriangle(int n) {
    List<List<Integer>> triangle = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        List<Integer> row = new ArrayList<>();
        int val = 1;
        for (int j = 0; j <= i; j++) {
            row.add(val);
            val = val * (i - j) / (j + 1);
        }
        triangle.add(row);
    }
    return triangle;
}
```


## Algorithm 22 — Spiral Order Matrix

### Description
Print a 2D matrix in spiral order - go right across the top, down the right side, left across the bottom, up the left side, then repeat for inner layers. It's like peeling an onion layer by layer. Example: For matrix:<br>[[1,2,3],<br> [4,5,6],<br> [7,8,9]]<br>Output is [1,2,3,6,9,8,7,4,5]. Time complexity O(m×n) where m and n are dimensions. Handle edge cases: empty matrix, 1×n matrix, m×1 matrix.

### Approach
Use four boundary pointers (top, right, bottom, left) to define the current layer, traverse each edge in order, then move boundaries inward for the next layer. Steps: 1. Use four boundary pointers: top, right, bottom, left to define current layer. 2. Process matrix layer by layer in spiral order (outside to inside). 3. For each layer, traverse four edges in order: top row, right column, bottom row, left column. 4. After processing each edge, adjust boundary pointer accordingly. 5. For top row: left to right, then increment top. 6. For right column: top to bottom, then decrement right. 7. For bottom row: right to left (if applicable), then decrement bottom. 8. For left column: bottom to top (if applicable), then increment left. 9. Continue until boundary pointers cross each other.

### Default Input
```
Property = Value
matrix = _complex array_
```

### Code
```java
public int[] spiralOrder(int[][] matrix) {
    List<Integer> ans = new ArrayList<>();
    int n = matrix.length;
    int m = matrix[0].length;
    int top = 0, left = 0, bottom = n - 1, right = m - 1;
    while (top <= bottom && left <= right) {
        for (int i = left; i <= right; ++i) ans.add(matrix[top][i]);
        top++;
        for (int i = top; i <= bottom; ++i) ans.add(matrix[i][right]);
        right--;
        if (top <= bottom) {
            for (int i = right; i >= left; --i) ans.add(matrix[bottom][i]);
            bottom--;
        }
        if (left <= right) {
            for (int i = bottom; i >= top; --i) ans.add(matrix[i][left]);
            left++;
        }
    }
    return ans.stream().mapToInt(i -> i).toArray();
}
```


