# Bit Manipulation Developer Handbook

## Single Number Problems (Finding Unique Elements)

### Single Number (All Others Appear Twice)
#### Description
Find the single element that appears only once in an array where every other element appears twice. It's like finding the odd one out. For example, in array [2,2,1], the number 1 appears only once while 2 appears twice. Similarly, in [4,1,2,1,2], the number 4 is the only element that appears once. The challenge is to find this unique element efficiently without using extra space. The solution takes advantage of the XOR operation, where XOR of a number with itself is 0 and XOR of any number with 0 is the number itself.

#### Approach
XOR all numbers together. Pairs cancel out to 0, leaving only the single number. Steps: 1. The problem asks us to find the single number in an array where every other number appears exactly twice. 2. A straightforward approach would involve using a hash map to count occurrences, but that would require O(n) extra space. 3. The optimal solution uses the XOR (exclusive or) operation, which has the following key properties: a. XOR of a number with itself is 0: a ^ a = 0. b. XOR is commutative: a ^ b = b ^ a. c. XOR is associative: (a ^ b) ^ c = a ^ (b ^ c). d. XOR with 0 gives the original number: a ^ 0 = a. 4. The algorithm works as follows: a. Initialize a variable XOR to 0. b. Iterate through the array and XOR each element with the running XOR value. c. Due to the properties of XOR, elements that appear twice will cancel out (become 0). d. The final XOR value will be the single element that appears only once. 5. For example, with array [2, 2, 1]: Start with XOR = 0. XOR = 0 ^ 2 = 2. XOR = 2 ^ 2 = 0 (the two 2's cancel out). XOR = 0 ^ 1 = 1. Result is 1, which is the single number. 6. This approach has excellent performance metrics: Time Complexity: O(n) where n is the size of the array. Space Complexity: O(1) as we only use a single variable regardless of input size. 7. This bitwise approach is not only efficient but elegant, as it leverages the mathematical properties of XOR to solve the problem in a single pass without extra space.

#### Default Input
```
nums = [2, 2, 1]
```

#### Code
```java
public int singleNumber(int[] nums) {
    int XOR = 0;
    for (int i = 0; i < nums.length; i++) {
        XOR ^= nums[i];    
    }
    return XOR;        
}
```

### Single Number II (All Others Appear Thrice)
#### Description
Find the single element that appears only once in an array where every other element appears three times. It's like finding the odd one out when everyone else appears in groups of three. For example, in array [2,2,3,2], the number 3 appears only once while 2 appears three times. Similarly, in [0,1,0,1,0,1,99], the number 99 is the only element that appears once. The solution must work without using extra space and handle cases where multiple bits might be set in the numbers. The approach tracks bit appearances using a state machine that counts bits appearing once, twice, or three times.

#### Approach
Use a state machine with two variables to track bits that appear once or twice. When a bit appears three times, reset it. Steps: 1. This problem extends the concept from Single Number I but with elements appearing three times instead of twice. 2. The simple XOR approach won't work here, as XOR cancels out elements that appear twice, not three times. 3. We need to track which bits have appeared 1 time, 2 times, or 3 times, and then reset the count when a bit appears for the 3rd time. 4. The solution uses a clever bit manipulation technique that implements a state machine: a. Use two variables, 'ones' and 'twos', to track the bits that have appeared once and twice respectively. b. For each number in the array: i. Update 'ones' to include new bits that appear for the first time and exclude bits that appear for the third time. ii. Update 'twos' to include bits that have appeared twice and exclude bits that appear for the third time. 5. The state transitions work as follows: a. When a bit appears for the first time: It gets set in 'ones' but not in 'twos'. b. When a bit appears for the second time: It gets cleared from 'ones' and set in 'twos'. c. When a bit appears for the third time: It gets cleared from both 'ones' and 'twos'. 6. After processing all numbers, 'ones' will contain the bits of the number that appears only once. 7. The expression (ones ^ nums[i] & ~twos) does the following: a. XOR the current bit with the incoming bit (ones ^ nums[i]). b. But only keep the result if this bit hasn't appeared twice already (~twos). 8. Similarly, (twos ^ nums[i] & ~ones) updates the bits that have appeared twice. 9. This implementation is elegant and maintains O(1) space complexity while handling the three-occurrence pattern. 10. Time Complexity: O(n) where n is the size of the array. 11. Space Complexity: O(1) as we only use two integer variables regardless of input size.

#### Default Input
```
nums = [2, 2, 3, 2]
```

#### Code
```java
public int singleNumberII(int[] nums) {
    int ones = 0, twos = 0;
    for (int i = 0; i < nums.length; i++) {
        ones = (ones ^ nums[i] & ~twos);
        twos = (twos ^ nums[i] & ~ones);
    }
    return ones;
}
```

### Single Number III (Two Singles, All Others Appear Twice)
#### Description
Find the two elements that appear only once in an array where all other elements appear twice. It's like finding two odd ones out. For example, in array [1,2,1,3,2,5], the numbers 3 and 5 appear only once while 1 and 2 appear twice. Similarly, in [2,1,2,3,4,1], the numbers 3 and 4 appear only once. The challenge is to find both unique elements efficiently. The solution uses XOR to first get the XOR of the two unique numbers, then uses a set bit in this XOR result to divide all numbers into two groups where the unique numbers will be in different groups.

#### Approach
XOR all numbers to get (a^b). Find a bit where they differ, use it to split into two groups, then XOR each group separately. Steps: 1. This problem is an extension of the Single Number problem, but here we need to find two numbers that appear only once while all others appear twice. 2. Using a simple XOR of all elements won't directly give us the answer, as it would combine the two unique numbers. 3. The key insight is that the XOR of all elements will give us (a ^ b), where a and b are our two unique numbers. 4. Since a and b are different, their XOR will have at least one bit set to 1, indicating a position where they differ. 5. The algorithm works in two phases: a. First, calculate the XOR of all elements in the array, which gives us (a ^ b). b. Find any set bit in this XOR result (a position where a and b differ). c. Use this bit to divide all numbers in the array into two groups: i. Numbers with this bit set to 1. ii. Numbers with this bit set to 0. d. Since each duplicate number appears twice, both copies will go into the same group. e. More importantly, a and b will go into different groups because they differ at this bit position. f. Now, XOR all numbers in each group separately to find a and b. 6. To find a set bit position efficiently, the code uses a clever bit manipulation trick: (XOR & (XOR - 1)) ^ XOR. a. (XOR & (XOR - 1)) clears the rightmost set bit in XOR. b. XORing this with XOR isolates just that rightmost set bit. 7. After dividing the numbers and calculating the two separate XORs, the final step sorts the results to ensure consistent output ordering. 8. Time Complexity: O(n) where n is the size of the array. 9. Space Complexity: O(1) as we only use a constant amount of extra space.

#### Default Input
```
nums = [1, 2, 1, 3, 2, 5]
```

#### Code
```java
public int[] singleNumberIII(int[] nums) {
    int n = nums.length;
    long XOR = 0;
    for(int i=0; i < n; i++) {
        XOR = XOR ^ nums[i];
    }
    int rightmost = (int)(XOR & (XOR - 1)) ^ (int)XOR;
    int XOR1 = 0, XOR2 = 0;
    for(int i=0; i < n; i++) {
        if((nums[i] & rightmost) != 0) {
            XOR1 = XOR1 ^ nums[i];
        }
        else {
            XOR2 = XOR2 ^ nums[i];
        }
    }
    if(XOR1 < XOR2) return new int[]{XOR1, XOR2};
    return new int[]{XOR2, XOR1};
}
```

## Arithmetic & Range Operations

### Divide Two Integers Without Multiplication or Division
#### Description
Find the quotient of two integers without using multiplication, division, or mod. It's like doing long division but using bit tricks. For example, dividing 10 by 3 should return 3 (integer division). The solution uses bit manipulation to simulate the long division process. For 22 divided by 3: first find that 3<<2 (12) fits into 22, giving 4 to quotient; then 3<<1 (6) fits into remaining 10, giving 2; finally 3 fits once into remaining 4, giving total quotient of 7. Handle edge cases like dividing by 1, -1, and potential overflow situations (e.g., Integer.MIN_VALUE / -1).

#### Approach
Simulate long division using bit shifts. Find the largest power of 2 where the shifted divisor fits, then subtract and repeat. Steps: 1. The problem requires us to find the quotient of two integers without using multiplication or division operators. 2. We can solve this using a bit manipulation approach that simulates the long division process we learn in elementary school. 3. First, handle the special cases: a. If dividend equals divisor, return 1. b. Determine the sign of the result based on the signs of dividend and divisor. c. Use absolute values to work with positive numbers for simplicity. 4. The main algorithm uses the following steps: a. While the dividend is greater than or equal to the divisor, find the largest power of 2 (let's call it p) such that (divisor << p) <= dividend. b. Add (1 << p) to the quotient (this represents adding 2^p to the result). c. Subtract (divisor * 2^p) from the dividend. d. Repeat until the dividend becomes smaller than the divisor. 5. This approach works because we're effectively finding how many times divisor can fit into dividend, but doing it efficiently by finding the largest chunks at each step. 6. For example, dividing 22 by 3: 3 << 2 = 12 fits into 22, so add 4 to result, subtract 12 from 22 = 10 remaining. 3 << 1 = 6 fits into 10, so add 2 to result, subtract 6 from 10 = 4 remaining. 3 << 0 = 3 fits into 4, so add 1 to result, subtract 3 from 4 = 1 remaining. 1 < 3, so we're done, quotient is 4 + 2 + 1 = 7. 7. Handle overflow cases as specified by the problem constraints (like Integer.MIN_VALUE / -1). 8. Time Complexity: O(log n) where n is the dividend, as we're essentially finding powers of 2. 9. Space Complexity: O(1) as we only use constant extra space.

#### Default Input
```
dividend = 10
divisor = 3
```

#### Code
```java
public int divide(int dividend, int divisor) {
    if(dividend == divisor) return 1;
    boolean isPositive = true;
    if(dividend >= 0 && divisor < 0) 
        isPositive = false;
    else if(dividend < 0 && divisor > 0)
        isPositive = false;
    int n = Math.abs(dividend);
    int d = Math.abs(divisor);
    int ans = 0;
    while(n >= d) {
        int count = 0;
        while(n >= (d << (count+1))) {
            count++;
        }
        ans += (1 << count);
        n -= d*(1 << count);
    }
    if(ans > Integer.MAX_VALUE && isPositive) 
        return Integer.MAX_VALUE;
    if(ans > Integer.MAX_VALUE && !isPositive)
        return Integer.MIN_VALUE;
    return isPositive ? ans : -1*ans;
}
```

### Range XOR (L to R)
#### Description
Calculate the XOR of all numbers in a range [L, R]. Instead of XORing each number, use a math trick: XOR(L to R) = XOR(1 to R) ⊕ XOR(1 to L-1). It's like canceling out overlapping parts. For example, for L=2 and R=5, we need to find 2⊕3⊕4⊕5. The naive approach of XORing each number would be inefficient for large ranges. Instead, we use the mathematical property along with the pattern that XOR from 1 to n follows a cycle of 4. For instance, XOR(1 to 5) = 1 and XOR(1 to 1) = 1, so XOR(2 to 5) = 1⊕1 = 0. This allows us to calculate XOR of any range in O(1) time regardless of the range size.

#### Approach
Use the formula XOR(L to R) = XOR(1 to R) ⊕ XOR(1 to L-1). Calculate XOR(1 to n) using a pattern based on n % 4. Steps: 1. The problem requires finding the XOR of all integers from L to R (inclusive). 2. A naive approach would iterate from L to R, calculating the XOR, but this would be inefficient for large ranges. 3. Instead, we leverage a mathematical property: XOR(L to R) = XOR(1 to R) ⊕ XOR(1 to L-1). This is because XOR is its own inverse (a ⊕ a = 0), so any number that appears in both ranges cancels out. 4. For calculating XOR from 1 to n efficiently, we observe a pattern in the XOR results: XOR from 1 to n follows a cyclic pattern with a period of 4: If n % 4 = 0, then XOR(1 to n) = n. If n % 4 = 1, then XOR(1 to n) = 1. If n % 4 = 2, then XOR(1 to n) = n+1. If n % 4 = 3, then XOR(1 to n) = 0. 5. This pattern allows us to calculate the XOR of any range in O(1) time, regardless of the size of the range. 6. For example, to find XOR from 2 to 5: XOR(1 to 5) = 1 (since 5 % 4 = 1). XOR(1 to 1) = 1. XOR(2 to 5) = XOR(1 to 5) ⊕ XOR(1 to 1) = 1 ⊕ 1 = 0. 7. The implementation has two functions: a. findRangeXOR(l, r): Applies the formula XOR(L to R) = XOR(1 to R) ⊕ XOR(1 to L-1). b. XORtillN(n): Uses the pattern to efficiently calculate XOR from 1 to n in O(1) time. 8. Time Complexity: O(1) regardless of the range size. 9. Space Complexity: O(1) as we use only constant extra space. 10. This approach showcases how understanding mathematical properties can lead to highly optimized solutions.

#### Default Input
```
l = 2
r = 5
```

#### Code
```java
public int findRangeXOR(int l, int r) {
    return XORtillN(l - 1) ^ XORtillN(r);
}

private int XORtillN(int n) {
    if(n % 4 == 1) return 1;
    if(n % 4 == 2) return n + 1;
    if(n % 4 == 3) return 0;
    return n;
}
```

## Set and Subset Generation

### Power Set (All Subsets)
#### Description
Generate all possible subsets of an array. For an array of size n, there are exactly 2^n subsets. It's like flipping switches - each element can be either included or not. For example, if the input array is [1,2,3], the output should be all possible subsets: [], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]. The solution uses bit manipulation where each bit position in a binary number from 0 to 2^n-1 represents whether to include the corresponding element in the subset. For example, for [1,2,3], the binary number 110 (decimal 6) represents the subset [1,2] as it has 1s at positions 0 and 1.

#### Approach
Use binary numbers as masks - each bit tells you whether to include that element. Steps: 1. The problem requires generating all possible subsets (the power set) of a given array. 2. For an array of size n, there are exactly 2^n possible subsets, ranging from the empty set to the full set. 3. We can elegantly solve this using bit manipulation, leveraging the binary representation of numbers to represent subset membership: a. For an array of size n, we generate all numbers from 0 to 2^n - 1 (represented as (1 << n) - 1 in code). b. Each number's binary representation serves as a mask indicating which elements to include in a subset. c. If the ith bit in the mask is set (1), we include the ith element from the array; if it's 0, we exclude it. 4. The algorithm works as follows: a. Calculate the total number of subsets as 2^n (represented as 1 << n). b. Iterate from 0 to 2^n - 1, with each number representing a unique combination: i. For each number, check which bits are set in its binary representation. ii. For each set bit at position i, include the corresponding element nums[i] in the current subset. iii. Add the constructed subset to the result list. 5. For example, with [1, 2, 3]: 0 (binary: 000) represents {} (empty subset). 1 (binary: 001) represents {1}. 2 (binary: 010) represents {2}. 3 (binary: 011) represents {1, 2}. 4 (binary: 100) represents {3}. 5 (binary: 101) represents {1, 3}. 6 (binary: 110) represents {2, 3}. 7 (binary: 111) represents {1, 2, 3}. 6. This bit manipulation approach is both elegant and efficient: Time Complexity: O(n * 2^n) where n is the size of the array. Space Complexity: O(n * 2^n) to store all subsets. 7. This method is significantly more efficient than recursive approaches for small to medium-sized inputs.

#### Default Input
```
nums = [1, 2, 3]
```

#### Code
```java
public List<List<Integer>> powerSet(int[] nums) {
    int n = nums.length;
    List<List<Integer>> ans = new ArrayList<>();
    int count = (1 << n);
    for (int val = 0; val < count; val++) {
        List<Integer> subset = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            if ((val & (1 << i)) != 0) {
                subset.add(nums[i]);
            }
        }
        ans.add(subset);
    }
    return ans;
}
```

## Bit Comparison and Counting

### Minimum Bit Flips to Convert Start to Goal
#### Description
Find the minimum number of bit flips needed to convert one number to another. A bit flip changes a bit from 0 to 1 or 1 to 0. It's like counting how many switches need to be flipped. For example, to convert start=10 (binary: 1010) to goal=7 (binary: 0111), we need 3 bit flips: flip the leftmost 1 to 0, second 0 to 1, and rightmost 0 to 1. The solution uses XOR to identify differing bit positions - XORing the numbers gives 1s in positions that need to be flipped. Therefore, the number of 1s in (start ^ goal) equals the minimum number of required flips. This works because XOR gives 1 exactly where bits differ between the two numbers.

#### Approach
XOR the two numbers to find where bits differ, then count the number of 1s in the result. Steps: 1. The problem asks for the minimum number of bit flips required to convert one integer (start) to another (goal). 2. A bit flip changes a 0 to 1 or a 1 to 0 at a specific position in the binary representation. 3. The key insight is that we only need to flip bits where the two numbers differ. If bits at the same position are identical, no flip is needed. 4. We can use the XOR operation to identify positions where bits differ: a. When we XOR two numbers, the result has 1s in positions where the bits differ and 0s where they are the same. b. Therefore, the number of 1s in (start ^ goal) equals the number of bit flips needed. 5. The algorithm works as follows: a. Compute XOR of start and goal to get a number where set bits indicate differing positions. b. Count the number of set bits (1s) in this XOR result. 6. For counting set bits, we use a standard bit manipulation technique: a. Check if the least significant bit is 1 using (num & 1). b. Right shift the number by 1 position to examine the next bit. c. Repeat for all bits (up to 32 bits for integers in Java). 7. For example, to convert 10 (binary: 1010) to 7 (binary: 0111): XOR result: 1010 ^ 0111 = 1101 (3 bits differ). Count of set bits in 1101 is 3, so 3 bit flips are needed. 8. Time Complexity: O(1) since we always process 32 bits for an integer. 9. Space Complexity: O(1) as we use only constant extra space. 10. This approach is both elegant and optimal, as there's no way to convert between the two numbers with fewer bit flips.

#### Default Input
```
start = 10
goal = 7
```

#### Code
```java
public int minBitsFlip(int start, int goal) {
    int num = start ^ goal;
    int count = 0;
    for (int i = 0; i < 32; i++) {
        count += (num & 1); 
        num = num >> 1;
    }
    return count;
}
```

