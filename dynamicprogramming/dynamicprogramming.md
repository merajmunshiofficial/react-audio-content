# Dynamic Programming Developer Handbook

## Sequence & Linear Array DP (1D)

### Climb Stairs
#### Description
Count how many ways you can climb n stairs if you can take 1 or 2 steps at a time. It's like the Fibonacci sequence - each stair's count depends on the previous two. For example, with n = 5, the total ways are 8 because: 1. [1,1,1,1,1], 2. [1,1,1,2], 3. [1,1,2,1], 4. [1,2,1,1], 5. [2,1,1,1], 6. [1,2,2], 7. [2,1,2], 8. [2,2,1]. Each sequence represents a valid way to climb the stairs, and we need to count all such unique sequences.

#### Approach
Use Fibonacci pattern: ways to reach stair i = ways to reach (i-1) + ways to reach (i-2). Build from bottom up. Steps: 1. The problem asks us to count the number of ways to climb to the nth stair when we can take either 1 or 2 steps at a time. 2. This is a classic dynamic programming problem that follows the pattern of the Fibonacci sequence. 3. To solve it, we create a bottom-up dynamic programming approach: a. Define a DP array where dp[i] represents the number of ways to reach the ith stair. b. Set the base cases: dp[0] = 1 (one way to reach the 0th stair - don't climb at all) and dp[1] = 1 (one way to reach the 1st stair - take one step). c. For each stair i from 2 to n, the number of ways to reach it is the sum of ways to reach the previous stair (dp[i-1]) and the stair before that (dp[i-2]). This is because we can either take a single step from stair i-1 or take a 2-step from stair i-2. 4. The recurrence relation is: dp[i] = dp[i-1] + dp[i-2]. 5. For example, with n = 5: dp[0] = 1 (base case). dp[1] = 1 (base case). dp[2] = dp[1] + dp[0] = 1 + 1 = 2. dp[3] = dp[2] + dp[1] = 2 + 1 = 3. dp[4] = dp[3] + dp[2] = 3 + 2 = 5. dp[5] = dp[4] + dp[3] = 5 + 3 = 8. So there are 8 different ways to climb to the 5th stair. 6. Time Complexity: O(n) as we iterate from 2 to n once. 7. Space Complexity: O(n) for storing the dp array, though this could be optimized to O(1) since we only need the last two values at any point.

#### Default Input
```
n = 5
```

#### Code
```java
public int climbStairs(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = 1;
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

### Frog Jump
#### Description
A frog wants to cross a river by jumping on stones. It can jump 1 or 2 steps, and each jump costs energy equal to the height difference. Find the minimum energy needed. It's like finding the cheapest path across. For example, with heights [10,20,30,10]: If the frog jumps one step each time (10→20→30→10), energy cost is |20-10| + |30-20| + |10-30| = 10+10+20 = 40. If it jumps using combination of 1 and 2 steps (10→30→10), energy cost is |30-10| + |10-30| = 20+20 = 40. After trying all possible jump combinations, we find that 40 is the minimum possible energy cost.

#### Approach
For each stone, calculate minimum energy to reach it from the previous two stones. Take the cheaper option. Steps: 1. The Frog Jump problem involves a frog that can jump either 1 or 2 steps at a time and wants to minimize the energy spent. 2. The energy required for a jump is the absolute difference in heights between the starting and ending positions. 3. We need to find the minimum total energy required to reach the last stone from the first one. 4. This is a classic dynamic programming problem that can be solved using a top-down approach with memoization: a. We define a state dp[i] that represents the minimum energy required to reach position i from position 0. b. Starting from the last position (n-1), we work backward to calculate the minimum energy for each position. 5. For each position i, the frog can jump to it from either position i-1 (taking 1 step) or position i-2 (taking 2 steps): a. If jumping from position i-1, the energy cost is dp[i-1] + abs(heights[i] - heights[i-1]). b. If jumping from position i-2, the energy cost is dp[i-2] + abs(heights[i] - heights[i-2]) (only if i > 1). c. We take the minimum of these two options. 6. The base case is dp[0] = 0, as no energy is required to start at the first position. 7. Example with heights [10, 20, 30, 10]: dp[0] = 0 (base case). dp[1] = dp[0] + abs(20 - 10) = 0 + 10 = 10. dp[2] = min(dp[1] + abs(30 - 20), dp[0] + abs(30 - 10)) = min(10 + 10, 0 + 20) = 20. dp[3] = min(dp[2] + abs(10 - 30), dp[1] + abs(10 - 20)) = min(20 + 20, 10 + 10) = 20. So the minimum energy required is 20. 8. Time Complexity: O(n) where n is the number of stones. 9. Space Complexity: O(n) for the memoization array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
heights = [10, 20, 30, 10]
```

#### Code
```java
public int frogJump(int[] heights) {
    int n = heights.length;
    int[] dp = new int[n];
    Arrays.fill(dp, -1);
    return frogJumpHelper(n - 1, heights, dp);
}

private int frogJumpHelper(int ind, int[] heights, int[] dp) {
    if (ind == 0) return 0;
    if (dp[ind] != -1) return dp[ind];
    int jumpOne = frogJumpHelper(ind - 1, heights, dp) + Math.abs(heights[ind] - heights[ind - 1]);
    int jumpTwo = Integer.MAX_VALUE;
    if (ind > 1)
        jumpTwo = frogJumpHelper(ind - 2, heights, dp) + Math.abs(heights[ind] - heights[ind - 2]);
    return dp[ind] = Math.min(jumpOne, jumpTwo);
}
```

### Frog Jump K Steps
#### Description
A frog can jump up to k steps at a time. Each jump costs energy equal to the height difference. Find the minimum energy to reach the last stone. It's like the basic frog jump but with more options. For example, with heights [10,20,30,10] and k=2: The frog can either jump one step at a time (10→20→30→10) costing |20-10|+|30-20|+|10-30| = 40 energy, or use a mix of 1 and 2 steps (10→30→10) costing |30-10|+|10-30| = 40 energy, or other combinations. After trying all possible jump patterns within k=2 steps, we find 40 is the minimum energy needed.

#### Approach
For each stone, check all k previous stones and pick the one that gives minimum energy. Steps: 1. The Frog Jump K Steps problem is an extension of the basic Frog Jump problem, where the frog can now jump up to K steps at a time instead of just 1 or 2. 2. We need to find the minimum energy required for the frog to reach the last stone from the first one, where the energy cost for a jump is the absolute difference in heights. 3. We use a top-down dynamic programming approach with memoization: a. Define dp[i] as the minimum energy required to reach position i from position 0. b. For each position i, the frog can jump from any of the previous k positions (i-1, i-2, ..., i-k) if they are valid. c. We need to find the jump that minimizes the energy cost. 4. The recurrence relation is: dp[i] = min(dp[i-j] + |heights[i] - heights[i-j]|) for all j from 1 to k where i-j ≥ 0. 5. The base case is dp[0] = 0, as no energy is required to start at the first position. 6. For example, with heights [10, 20, 30, 10] and k = 2: dp[0] = 0 (base case). dp[1] = dp[0] + abs(20 - 10) = 0 + 10 = 10 (can only jump from position 0). dp[2] = min(dp[1] + abs(30 - 20), dp[0] + abs(30 - 10)) = min(10 + 10, 0 + 20) = 20. dp[3] = min(dp[2] + abs(10 - 30), dp[1] + abs(10 - 20)) = min(20 + 20, 10 + 10) = 20. So the minimum energy required is 20. 7. If k were larger, we would check more previous positions for each step. 8. The implementation uses memoization to avoid recalculating states we've already computed. 9. Time Complexity: O(n * k) where n is the number of stones and k is the maximum number of steps the frog can take. 10. Space Complexity: O(n) for the memoization array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
heights = [10, 20, 30, 10]
k = 2
```

#### Code
```java
public int frogJumpK(int[] heights, int k) {
    int n = heights.length;
    int[] dp = new int[n];
    Arrays.fill(dp, -1);
    return frogJumpKHelper(n - 1, heights, k, dp);
}

private int frogJumpKHelper(int ind, int[] heights, int k, int[] dp) {
    if (ind == 0) return 0;
    if (dp[ind] != -1) return dp[ind];
    int minEnergy = Integer.MAX_VALUE;
    for (int j = 1; j <= k; j++) {
        if (ind - j >= 0) {
            int energy = frogJumpKHelper(ind - j, heights, k, dp) + Math.abs(heights[ind] - heights[ind - j]);
            minEnergy = Math.min(minEnergy, energy);
        }
    }
    return dp[ind] = minEnergy;
}
```

### House Robber
#### Description
Rob houses to maximize money, but you can't rob two adjacent houses. It's like picking the best combination while avoiding neighbors. For example, with money in houses [2,7,9,3,1], the maximum amount you can rob is 12: rob house 1 (with 2) + rob house 3 (with 9) + rob house 5 (with 1) = 12. If you try other combinations like [7,3] = 10 or [2,9,1] = 12, you'll find that [2,9,1] gives the optimal solution without robbing any adjacent houses.

#### Approach
For each house, decide: rob it (skip previous) or skip it (keep previous max). Take the option that gives more money. Steps: 1. The House Robber problem asks us to find the maximum amount of money that can be robbed from a row of houses without robbing adjacent houses. 2. This is a classic dynamic programming problem that can be approached with a top-down (recursive with memoization) strategy. 3. We define a state dp[i] that represents the maximum amount of money that can be robbed up to and including house i. 4. For each house at index i, we have two choices: a. Rob the current house: In this case, we add its value to the maximum amount that can be robbed up to i-2 (since we can't rob adjacent houses). b. Skip the current house: In this case, the maximum amount is the same as the maximum amount up to i-1. 5. The recurrence relation is: dp[i] = max(nums[i] + dp[i-2], dp[i-1]). 6. The base cases are: a. dp[-1] = 0 (no houses to rob). b. dp[0] = nums[0] (only one house to rob). 7. Example with nums = [2, 7, 9, 3, 1]: Start with the last house (ind = 4): If we rob it, we get 1 + houseRobberHelper(2) = 1 + 11 = 12. If we don't rob it, we get houseRobberHelper(3) = 12. Maximum is 12. For ind = 3: If we rob it, we get 3 + houseRobberHelper(1) = 3 + 7 = 10. If we don't rob it, we get houseRobberHelper(2) = 11. Maximum is 11. For ind = 2: If we rob it, we get 9 + houseRobberHelper(0) = 9 + 2 = 11. If we don't rob it, we get houseRobberHelper(1) = 7. Maximum is 11. For ind = 1: If we rob it, we get 7 + houseRobberHelper(-1) = 7 + 0 = 7. If we don't rob it, we get houseRobberHelper(0) = 2. Maximum is 7. For ind = 0: Only one house, so the answer is 2. The final answer is 12. 8. Time Complexity: O(n) where n is the number of houses. 9. Space Complexity: O(n) for the memoization array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
nums = [2, 7, 9, 3, 1]
```

#### Code
```java
public int houseRobber(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, -1);
    return houseRobberHelper(n - 1, nums, dp);
}

private int houseRobberHelper(int ind, int[] nums, int[] dp) {
    if (ind < 0) return 0;
    if (dp[ind] != -1) return dp[ind];
    int pick = nums[ind] + houseRobberHelper(ind - 2, nums, dp);
    int notPick = houseRobberHelper(ind - 1, nums, dp);
    return dp[ind] = Math.max(pick, notPick);
}
```

### Minimum Triangle Sum
#### Description
Find the minimum path sum from top to bottom of a triangle. At each step, move to one of the two adjacent numbers below. It's like finding the cheapest route down a pyramid. For example, with triangle [[2],[3,4],[6,5,7],[4,1,8,3]]: Starting from top '2', we can move to either '3' or '4'. From '3' we can move to '6' or '5', from '4' we can move to '5' or '7', and so on. One possible path is 2→3→5→1, with sum 11. Another is 2→4→7→3, with sum 16. After trying all possible paths, we find that 2→3→5→1 gives the minimum sum of 11.

#### Approach
For each position, the minimum path sum is its value plus the minimum from the two positions below it. Work from bottom to top. Steps: 1. The Minimum Triangle Sum problem asks us to find the minimum path sum from the top to the bottom of a triangle, where at each step, we can move to one of the two adjacent numbers in the row below. 2. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the minimum path sum starting from position (i, j) to the bottom of the triangle. b. For each position (i, j), we have two choices: move to (i+1, j) or (i+1, j+1). c. The minimum path sum from (i, j) is the value at triangle[i][j] plus the minimum of the path sums from these two next positions. 3. The recurrence relation is: dp[i][j] = triangle[i][j] + min(dp[i+1][j], dp[i+1][j+1]). 4. The base case is the bottom row of the triangle, where dp[n-1][j] = triangle[n-1][j] for all valid j. 5. We start from the top of the triangle at position (0, 0) and compute the minimum path sum. 6. Example with triangle = [[2],[3,4],[6,5,7],[4,1,8,3]]: Starting from the top element 2, we need to find the minimum path to the bottom. From position (0,0), we can move to (1,0) or (1,1). From (1,0), the minimum path sum is 3 + min(minTriangleSumHelper(2, 0), minTriangleSumHelper(2, 1)) = 3 + min(path through 6, path through 5). Working through all positions recursively with memoization... The minimum path is 2 → 3 → 5 → 1, with a total sum of 11. 7. Time Complexity: O(n²) where n is the number of rows in the triangle. This is because there are n*(n+1)/2 positions in the triangle. 8. Space Complexity: O(n²) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
triangle = [[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]
```

#### Code
```java
public int minTriangleSum(List<List<Integer>> triangle) {
    int n = triangle.size();
    int[][] dp = new int[n][n];
    for (int[] row : dp) Arrays.fill(row, -1);
    return minTriangleSumHelper(0, 0, triangle, dp);
}

private int minTriangleSumHelper(int i, int j, List<List<Integer>> triangle, int[][] dp) {
    if (i == triangle.size() - 1) return triangle.get(i).get(j);
    if (dp[i][j] != -1) return dp[i][j];
    
    int down = triangle.get(i).get(j) + minTriangleSumHelper(i + 1, j, triangle, dp);
    int diagonal = triangle.get(i).get(j) + minTriangleSumHelper(i + 1, j + 1, triangle, dp);
    
    return dp[i][j] = Math.min(down, diagonal);
}
```

### Minimum Operations to Make Array Equal
#### Description
Find the minimum operations to make all array elements equal. Each operation increases one element by 1 and decreases another by 1. The sum stays constant, so all elements must become the mean. For example, with array [1,2,3,4,5]: To make all elements 3 (the mean), we need: Operation 1: Decrease 5 by 1 and increase 1 by 1, getting [2,2,3,4,4]. Operation 2: Decrease 4 by 1 and increase 2 by 1, getting [3,2,3,3,4]. Operation 3: Decrease 4 by 1 and increase 2 by 1, getting [3,3,3,3,3]. Thus, we need minimum 3 operations.

#### Approach
Calculate the mean. Sum absolute differences from mean, then divide by 2 (each operation affects two elements). Steps: 1. The Minimum Operations to Make Array Equal problem asks us to find the minimum number of operations needed to make all elements in the array equal, where each operation involves increasing one element by 1 and decreasing another element by 1. 2. This is actually more of a mathematical problem than a traditional dynamic programming problem. The key insights are: a. The sum of all elements in the array remains constant after any operation (since we're adding 1 to one element and subtracting 1 from another). b. Therefore, if all elements are to become equal, each must equal the mean of the original array. c. The mean must be an integer for the problem to have a solution (otherwise return -1). 3. The steps to solve this problem are: a. Calculate the sum of all elements in the array. b. Check if the sum is divisible by the number of elements (n). If not, return -1 (impossible to make all elements equal). c. Calculate the target value that all elements should become: target = sum / n. d. Sum up the absolute differences between each element and the target value. e. Divide this sum by 2 to get the minimum number of operations required (since each operation changes two elements). 4. The division by 2 is necessary because each absolute difference is counted twice: once for the element that needs to be decreased and once for the element that needs to be increased. 5. Example with nums = [1, 2, 3, 4, 5]: Sum = 15, n = 5, so target = 15/5 = 3. Sum of absolute differences = |1-3| + |2-3| + |3-3| + |4-3| + |5-3| = 2 + 1 + 0 + 1 + 2 = 6. Minimum operations = 6/2 = 3. 6. Time Complexity: O(n) where n is the size of the array. 7. Space Complexity: O(1) as we only use a few variables regardless of the input size.

#### Default Input
```
nums = [1, 2, 3, 4, 5]
```

#### Code
```java
public int minOperations(int[] nums) {
    int n = nums.length;
    int sum = 0;
    for (int num : nums) sum += num;
    if (sum % n != 0) return -1;
    int target = sum / n;
    int operations = 0;
    for (int num : nums) {
        operations += Math.abs(num - target);
    }
    return operations / 2;
}
```

### Non-Adjacent Elements Maximum Sum
#### Description
Find the maximum sum by selecting elements with no two adjacent. It's the same as House Robber - pick elements to maximize sum while skipping neighbors. For example, with array [3,2,5,10,7]: If we pick 3, we can't pick 2. Some possible selections are [3,5,7] with sum 15, [3,10] with sum 13, [2,10] with sum 12. After trying all possibilities, we find that selecting elements [3,5,7] gives the maximum sum of 15 while ensuring no two adjacent elements are picked.

#### Approach
For each element, decide: pick it (skip previous) or skip it (keep previous max). Take the option that gives more sum. Steps: 1. The Non-Adjacent Elements Maximum Sum problem (also known as the House Robber problem) asks us to find the maximum sum of elements in an array such that no two adjacent elements are included in the sum. 2. This is a classic dynamic programming problem where at each position, we need to make a choice that maximizes our overall result. 3. We use a top-down dynamic programming approach with memoization: a. Define dp[i] as the maximum sum we can achieve considering the elements from index 0 to index i. b. For each element at index i, we have two choices: i. Pick the element: In this case, we add its value to the maximum sum we can achieve up to index i-2 (skipping the adjacent element). ii. Skip the element: In this case, the maximum sum remains the same as what we can achieve up to index i-1. c. We take the maximum of these two choices. 4. The recurrence relation is: dp[i] = max(nums[i] + dp[i-2], dp[i-1]). 5. Base cases: a. dp[-1] = 0 (no elements to pick). b. dp[0] = nums[0] (only one element to pick). 6. Example with nums = [3, 2, 5, 10, 7]: For i = 0: dp[0] = 3 (only element available). For i = 1: dp[1] = max(2 + dp[-1], dp[0]) = max(2 + 0, 3) = 3. For i = 2: dp[2] = max(5 + dp[0], dp[1]) = max(5 + 3, 3) = 8. For i = 3: dp[3] = max(10 + dp[1], dp[2]) = max(10 + 3, 8) = 13. For i = 4: dp[4] = max(7 + dp[2], dp[3]) = max(7 + 8, 13) = 15. The maximum sum of non-adjacent elements is 15. 7. Time Complexity: O(n) where n is the size of the array. 8. Space Complexity: O(n) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
nums = [3, 2, 5, 10, 7]
```

#### Code
```java
public int nonAdjacent(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, -1);
    return nonAdjacentHelper(n - 1, nums, dp);
}

private int nonAdjacentHelper(int ind, int[] nums, int[] dp) {
    if (ind < 0) return 0;
    if (dp[ind] != -1) return dp[ind];
    
    int pick = nums[ind] + nonAdjacentHelper(ind - 2, nums, dp);
    int notPick = nonAdjacentHelper(ind - 1, nums, dp);
    return dp[ind] = Math.max(pick, notPick);
}
```

### Count Ways to Reach Nth Stair
#### Description
Given a staircase with n stairs, count the number of distinct ways to climb to the top if you can climb either 1 or 2 stairs at a time. For example, if n=4: You can climb as [1,1,1,1], [1,1,2], [1,2,1], [2,1,1], or [2,2], giving 5 total ways. Similarly, for n=3, you can climb as [1,1,1], [1,2], or [2,1], giving 3 ways. For n=2, you can climb as [1,1] or [2], giving 2 ways. The pattern follows the Fibonacci sequence where each number represents the ways to reach that stair.

#### Approach
1. The Count Ways to Reach Nth Stair problem asks us to count the number of ways to climb to the nth stair when we can take either 1 or 2 steps at a time.
2. This is a classic dynamic programming problem that follows the pattern of the Fibonacci sequence.
3. For each stair i, we can reach it either by taking a single step from stair i-1 or by taking a 2-step from stair i-2.
4. We use a top-down dynamic programming approach with memoization:
   a. Define dp[i] as the number of ways to reach the ith stair.
   b. The recurrence relation is: dp[i] = dp[i-1] + dp[i-2]
   c. Base cases are:
      i. dp[0] = 1 (one way to reach the 0th stair - don't climb at all)
      ii. dp[1] = 1 (one way to reach the 1st stair - take one step)
      iii. For negative i, we return 0 (can't go below the ground)
5. Example with n = 4:
   a. dp[4] = dp[3] + dp[2]
   b. dp[3] = dp[2] + dp[1] = dp[2] + 1
   c. dp[2] = dp[1] + dp[0] = 1 + 1 = 2
   d. dp[3] = 2 + 1 = 3
   e. dp[4] = 3 + 2 = 5
   So there are 5 ways to reach the 4th stair:
   - 1+1+1+1
   - 1+1+2
   - 1+2+1
   - 2+1+1
   - 2+2
6. Time Complexity: O(n) because each stair is computed exactly once thanks to memoization.
7. Space Complexity: O(n) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
n = 4
```

#### Code
```java
public int count(int n) {
    int[] dp = new int[n + 1];
    Arrays.fill(dp, -1);
    return countHelper(n, dp);
}

private int countHelper(int n, int[] dp) {
    if (n == 0) return 1;
    if (n < 0) return 0;
    if (dp[n] != -1) return dp[n];
    
    return dp[n] = countHelper(n - 1, dp) + countHelper(n - 2, dp);
}
```

## Knapsack & Resource Optimization

### 0/1 Knapsack
#### Description
Pack a knapsack with items to maximize value without exceeding weight limit. Each item can be taken at most once - it's like packing for a trip where you can't split items. For example, with weights [1,2,4,5] and values [5,4,8,6], and capacity W=5, we can take items with weights [1,4] achieving maximum value of 13 (5+8). Or with weights [2,4] getting value 12 (4+8). By systematically evaluating all valid combinations, we can determine that [1,4] gives the optimal solution of value 13.

#### Approach
For each item, decide: take it or leave it. If you take it, add its value and reduce capacity. Choose the option that gives maximum value. Steps: 1. The 0/1 Knapsack problem involves selecting items to maximize value while staying within a weight constraint. 2. The key constraint is that each item can either be taken in its entirety (1) or left out (0) - hence the name "0/1 Knapsack". 3. We use a top-down dynamic programming approach with memoization, which involves: a. Creating a 2D DP array where dp[i][w] represents the maximum value that can be obtained using the first i items with weight capacity w. b. For each item, we have two choices: either take it or leave it. 4. The recursive logic works as follows: a. Base cases: i. If there are no items left (ind < 0) or the knapsack has no capacity (W = 0), return 0. b. Recursive cases: i. For each item at index ind, consider two options: Not taking the item: Get the maximum value without including the current item. Taking the item: If the item's weight fits in the remaining capacity, add its value plus the maximum value obtainable with the remaining capacity and previous items. ii. Choose the maximum of these two options. c. Use memoization to avoid recalculating states we've already seen. 5. The implementation uses a 2D array dp[n][W+1] for memoization, where n is the number of items and W is the knapsack capacity. 6. For example, with weights [1, 2, 4, 5], values [5, 4, 8, 6], n=4, W=5: When considering the 4th item (ind=3), we can either leave it (W=5 remains) or take it (but its weight is 5, so W=0 remains). The maximum value we get is max(knapsack01Helper(2, 5), 6 + knapsack01Helper(2, 0)) = max of previous items with W=5, or value of current item (6) plus previous items with W=0. 7. Time Complexity: O(n * W) where n is the number of items and W is the knapsack capacity. 8. Space Complexity: O(n * W) for the memoization table, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
wt = [1, 2, 4, 5]
val = [5, 4, 8, 6]
n = 4
W = 5
```

#### Code
```java
public int knapsack01(int[] wt, int[] val, int n, int W) {
    int[][] dp = new int[n][W + 1];
    for (int[] row : dp) {
        Arrays.fill(row, -1);
    }
    return knapsack01Helper(wt, val, n - 1, W, dp);
}

private int knapsack01Helper(int[] wt, int[] val, int ind, int W, int[][] dp) {
    if (ind < 0 || W == 0) {
        return 0;
    }
    if (dp[ind][W] != -1) {
        return dp[ind][W];
    }
    int notTaken = knapsack01Helper(wt, val, ind - 1, W, dp);
    int taken = 0;
    if (wt[ind] <= W) {
        taken = val[ind] + knapsack01Helper(wt, val, ind - 1, W - wt[ind], dp);
    }
    dp[ind][W] = Math.max(notTaken, taken);
    return dp[ind][W];
}
```

### Unbounded Knapsack
#### Description
Pack a knapsack to maximize value, but unlike 0/1 knapsack, you can use each item multiple times. It's like having unlimited supply of each item. For example, with weights [2,3,4] and values [1,2,5], and capacity W=7: We could take item 1 three times (weight 6, value 3), or items 2,2,3 (weight 6, value 4), or items 1,4 (weight 6, value 6). After trying all possibilities including using items multiple times, we find that taking item 3 once and item 2 once (weight 7, value 7) gives the maximum value.

#### Approach
Use a 1D array instead of 2D. For each capacity, try each item and see if taking it (multiple times allowed) gives better value. Steps: 1. The Unbounded Knapsack problem is a variation of the 0/1 Knapsack problem where we can pick an item multiple times (unlimited supply of each item). 2. The goal remains the same: maximize the total value while keeping the total weight within the knapsack capacity. 3. Unlike the 0/1 Knapsack where each item can be taken at most once, here we can take as many instances of an item as we want as long as we don't exceed the capacity. 4. We use a bottom-up dynamic programming approach with a 1D array (instead of a 2D array used in 0/1 Knapsack): a. Create a DP array dp[] of size W+1 where dp[j] represents the maximum value that can be obtained with a knapsack of capacity j. b. Initialize dp[0] = 0 (base case: with 0 capacity, we can't include any items). c. For each item i: i. For each capacity j from the weight of the current item to the maximum capacity: Consider taking the current item and add its value to the maximum value achievable with the remaining capacity. Update dp[j] if this gives a better result than the current dp[j]. 5. The recurrence relation is: dp[j] = max(dp[j], dp[j-wt[i]] + val[i]) for all valid j. 6. Example with weights [2, 3, 4], values [1, 2, 5], and W = 7: Initialize dp = [0, 0, 0, 0, 0, 0, 0, 0]. Process item 0 (wt=2, val=1): dp[2] = max(dp[2], dp[0] + 1) = 1. dp[3] = max(dp[3], dp[1] + 1) = 1. ... dp[7] = max(dp[7], dp[5] + 1) = 3. After all items, dp[7] = 12 (maximum value with capacity 7). 7. Time Complexity: O(n * W) where n is the number of items and W is the knapsack capacity. 8. Space Complexity: O(W) for the dp array, much more efficient than the O(n * W) required for the 0/1 Knapsack problem.

#### Default Input
```
wt = [2, 3, 4]
val = [1, 2, 5]
n = 3
W = 7
```

#### Code
```java
public int unboundedKnapsack(int[] wt, int[] val, int n, int W) {
    int[] dp = new int[W + 1];
    for (int i = 0; i < n; i++) {
        for (int j = wt[i]; j <= W; j++) {
            dp[j] = Math.max(dp[j], dp[j - wt[i]] + val[i]);
        }
    }
    return dp[W];
}
```

### Coin Change (Count Ways)
#### Description
Count how many ways you can make a target amount using given coins. Each coin can be used multiple times. It's like counting all possible combinations to reach a sum. For example, with coins [1,2,5] and target amount 5: We can make 5 using [1,1,1,1,1], or [1,1,1,2], or [1,2,2], or [5], giving us 4 different ways. Similarly, for amount 3 with the same coins, we can use [1,1,1] or [1,2], giving us 2 ways. Note that [2,1] is considered the same as [1,2] since we're counting combinations, not permutations.

#### Approach
Process coins one by one. For each coin, update all amounts that can be made using it. The order matters - outer loop over coins prevents counting permutations. Steps: 1. This problem asks us to count the number of different ways we can make up a given amount using the available coin denominations, where each coin can be used unlimited times (unbounded knapsack variation). 2. We use a bottom-up dynamic programming approach to count the combinations for each amount from 0 to the target amount. 3. The key steps in the approach are: a. Create a DP array dp[] of size amount+1, where dp[i] represents the number of ways to make amount i using the given coins. b. Initialize dp[0] = 1 because there is exactly one way to make amount 0 (by not selecting any coin). c. For each coin denomination: i. For each amount from the coin's value to the target amount: Add the number of ways to make the current amount without the current coin (dp[i]) with the number of ways to make the remaining amount after using the current coin (dp[i - coin]). 4. The recurrence relation is: dp[i] += dp[i - coin] for each coin and valid amount i. 5. The ordering of loops is critical for this problem: a. Outer loop over coins and inner loop over amounts ensures that we count each combination exactly once, avoiding duplicates where the same coins are used in different orders. 6. Example with coins [1, 2, 5] and amount = 5: Initialize dp = [1, 0, 0, 0, 0, 0] (dp[0] = 1, all others 0). Process coin 1: dp[1] += dp[0] = 1. dp[2] += dp[1] = 1. dp[3] += dp[2] = 1. dp[4] += dp[3] = 1. dp[5] += dp[4] = 1. After this: dp = [1, 1, 1, 1, 1, 1]. Process coin 2: dp[2] += dp[0] = 1 + 1 = 2. dp[3] += dp[1] = 1 + 1 = 2. dp[4] += dp[2] = 1 + 2 = 3. dp[5] += dp[3] = 1 + 2 = 3. After this: dp = [1, 1, 2, 2, 3, 3]. Process coin 5: dp[5] += dp[0] = 3 + 1 = 4. Final result: dp = [1, 1, 2, 2, 3, 4]. So there are 4 ways to make amount 5 with coins [1, 2, 5]: 1+1+1+1+1, 1+1+1+2, 1+2+2, 5. 7. Time Complexity: O(n * amount) where n is the number of coin denominations. 8. Space Complexity: O(amount) for the dp array.

#### Default Input
```
coins = [1, 2, 5]
amount = 5
```

#### Code
```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;
    for (int coin : coins) {
        for (int i = coin; i <= amount; i++) {
            dp[i] += dp[i - coin];
        }
    }
    return dp[amount];
}
```

### Target Sum
#### Description
Find how many ways to assign + and - signs to numbers so their sum equals the target. It's like splitting numbers into two groups with a specific difference. For example, with nums=[1,1,1,1,1] and target=3: We can assign signs as +1+1+1-1+1=3, +1-1+1+1+1=3, +1+1-1+1+1=3, etc. In total, there are 5 different ways to assign signs to get sum=3: [+1,+1,+1,-1,+1], [+1,-1,+1,+1,+1], [+1,+1,-1,+1,+1], [-1,+1,+1,+1,+1], [+1,+1,+1,+1,-1]. Each way gives us exactly the target sum of 3.

#### Approach
Transform to subset sum: find subsets with sum = (totalSum + target)/2. Then count how many ways to form such subsets. Steps: 1. The Target Sum problem asks us to find the number of ways to assign + and - signs to each number in the array such that the resulting sum equals the target value. 2. This problem can be transformed into a subset sum problem as follows: a. If we assign + to some numbers (subset S1) and - to others (subset S2), then: S1 - S2 = target. b. We also know that S1 + S2 = totalSum (sum of all numbers in the array). c. Solving these equations: S1 = (totalSum + target) / 2. d. So, the problem becomes: find the count of subsets with sum equal to (totalSum + target) / 2. 3. However, we need to check two conditions before proceeding: a. If (totalSum + target) is odd, it's impossible to find such a subset since we're dealing with integers. b. If (totalSum + target) is negative, it's impossible since subset sums cannot be negative with non-negative inputs. 4. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the number of ways to form a subset with sum j using the first i elements of the array. b. For each element, we have two choices: either include it in the subset or exclude it. 5. The recurrence relation is: dp[i][j] = dp[i-1][j] (not taking the current element) + dp[i-1][j-nums[i]] (taking the current element, if j >= nums[i]). 6. Base cases: a. If we've processed all elements (i = 0): i. If target = 0 and nums[0] = 0, return 2 (we can either include or exclude the 0). ii. If target = 0 or target = nums[0], return 1. iii. Otherwise, return 0. 7. Example with nums = [1, 1, 1, 1, 1] and target = 3: a. totalSum = 5, s2 = (totalSum + target) / 2 = 4. b. We need to find the number of subsets with sum 4. c. Process through the recursive solution with memoization... d. Final result: 5 ways to assign + and - to get a sum of 3. 8. Time Complexity: O(n * sum) where n is the number of elements and sum is the calculated target subset sum. 9. Space Complexity: O(n * sum) for the dp table, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
n = 5
target = 3
nums = [1, 1, 1, 1, 1]
```

#### Code
```java
public int targetSum(int n, int target, int[] nums) {
    int totSum = 0;
    for (int num : nums) {
        totSum += num;
    }
    if (totSum - target < 0 || (totSum - target) % 2 == 1) return 0;
    int s2 = (totSum - target) / 2;
    int[][] dp = new int[n][s2 + 1];
    for (int[] row : dp) {
        Arrays.fill(row, -1);
    }
    return targetSumHelper(n - 1, s2, nums, dp);
}

private int targetSumHelper(int ind, int target, int[] arr, int[][] dp) {
    if (ind == 0) {
        if (target == 0 && arr[0] == 0) return 2;
        if (target == 0 || target == arr[0]) return 1;
        return 0;
    }
    if (dp[ind][target] != -1) return dp[ind][target];

    int notTaken = targetSumHelper(ind - 1, target, arr, dp);
    int taken = 0;
    if (arr[ind] <= target) {
        taken = targetSumHelper(ind - 1, target - arr[ind], arr, dp);
    }
    return dp[ind][target] = notTaken + taken;
}
```

### Max Coins
#### Description
Burst balloons to maximize coins. When you burst a balloon, you get coins = left × current × right. The order matters - it's like popping bubbles in the best sequence. For example, with balloons [3,1,5,8]: If we burst 1 first, we get 3×1×5 = 15 coins, then either 3×5×8 or 3×8×5 for next burst. Different bursting orders give different total coins: bursting 5 first gives 3×5×8 = 120, then 3×8×1 = 24, then 3×1 = 3, total 147. After trying all possible bursting orders, we find the maximum coins possible.

#### Approach
Think backwards: which balloon should be burst last in each range? For each range, try each balloon as the last one and pick the best. Steps: 1. In the Balloon Burst (Max Coins) problem, we have n balloons, each with a number on it. When a balloon is burst, we collect coins equal to nums[left] * nums[i] * nums[right], where left and right are the adjacent non-burst balloons. 2. The goal is to burst all balloons to collect the maximum possible number of coins. 3. This is a challenging problem because the order of bursting affects the outcome. We use a dynamic programming approach with the following key insight: a. Instead of thinking about the order in which balloons are burst, we think about the order in which balloons are kept until the end. b. For each subproblem, we consider which balloon is the last to be burst in that range. 4. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the maximum coins that can be collected by bursting all balloons in the range [i, j]. b. For each range [i, j], we try each balloon k in the range as the last one to burst. c. The cost of bursting all balloons with k as the last one is: newNums[i-1] * newNums[k] * newNums[j+1] (coins from bursting k with its final neighbors) + dp[i][k-1] (coins from bursting all balloons to the left of k) + dp[k+1][j] (coins from bursting all balloons to the right of k). 5. We add two dummy balloons with value 1 at the beginning and end of the array to simplify boundary conditions. 6. The recurrence relation is: dp[i][j] = max(dp[i][j], newNums[i-1] * newNums[k] * newNums[j+1] + dp[i][k-1] + dp[k+1][j]) for all k from i to j. 7. The base case is when i > j, meaning there are no balloons in the range, so dp[i][j] = 0. 8. Example with nums = [3, 1, 5, 8]: Add dummy balloons: newNums = [1, 3, 1, 5, 8, 1]. For the original array (positions 1 to 4 in newNums), we need to calculate dp[1][4]. Try each balloon as the last one to burst: Last burst at position 1: 1*3*1 + dp[1][0] + dp[2][4]. Last burst at position 2: 1*1*5 + dp[1][1] + dp[3][4]. Last burst at position 3: 1*5*8 + dp[1][2] + dp[4][4]. Last burst at position 4: 1*8*1 + dp[1][3] + dp[5][4]. Calculate each subproblem recursively with memoization. The maximum coins collectible is 167. 9. Time Complexity: O(n³) where n is the number of balloons. 10. Space Complexity: O(n²) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
nums = [3, 1, 5, 8]
```

#### Code
```java
public int maxCoins(int[] nums) {
    int n = nums.length;
    int[] newNums = new int[n + 2];
    newNums[0] = 1;
    newNums[n + 1] = 1;
    for (int i = 0; i < n; i++) {
        newNums[i + 1] = nums[i];
    }
    int[][] dp = new int[n + 2][n + 2];
    for (int[] row : dp) Arrays.fill(row, -1);
    return maxCoinsHelper(1, n, newNums, dp);
}

private int maxCoinsHelper(int i, int j, int[] nums, int[][] dp) {
    if (i > j) return 0;
    if (dp[i][j] != -1) return dp[i][j];
    
    int maxi = Integer.MIN_VALUE;
    for (int ind = i; ind <= j; ind++) {
        int cost = nums[i - 1] * nums[ind] * nums[j + 1] + 
                  maxCoinsHelper(i, ind - 1, nums, dp) + 
                  maxCoinsHelper(ind + 1, j, nums, dp);
        maxi = Math.max(maxi, cost);
    }
    return dp[i][j] = maxi;
}
```

### Count Partitions with Given Difference
#### Description
Count how many ways to split an array into two subsets with a given sum difference. It's like Target Sum but counting ways instead of checking existence. For example, with array [1,1,2,3] and d=1: We can partition it as {1,1,2} and {3} (difference=4-3=1), or {1,3} and {1,2} (difference=4-3=1), or {3,1} and {1,2} (difference=4-3=1). Total 3 ways exist to partition with difference 1. Another example: with array [1,2,3] and d=1, no partition exists because all possible partitions ([1,2] and [3], [1,3] and [2], etc.) have differences other than 1.

#### Approach
Transform to subset sum: find subsets with sum = (totalSum + d)/2. Then count how many ways to form such subsets. Steps: 1. The Count Partitions with Given Difference problem asks us to count the number of ways to partition an array into two subsets S1 and S2 such that the difference between their sums is equal to a given value D. 2. This problem can be transformed into a subset sum problem using the following steps: a. Let S1 and S2 be the two subsets, and totalSum be the sum of all elements in the array. b. We know that S1 + S2 = totalSum and S1 - S2 = D. c. Solving these equations: S1 = (totalSum + D) / 2. d. So the problem becomes: count the number of subsets with sum equal to (totalSum + D) / 2. 3. Before proceeding, we need to check two conditions: a. If (totalSum + D) is odd, it's impossible to find such subsets since we're dealing with integers. b. If (totalSum + D) is negative, it's impossible since subset sums cannot be negative with non-negative inputs. 4. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the number of ways to form a subset with sum j using the first i elements of the array. b. For each element, we have two choices: either include it in the subset or exclude it. 5. The recurrence relation is: dp[i][j] = dp[i-1][j] (not taking the current element) + dp[i-1][j-arr[i]] (taking the current element, if j >= arr[i]). 6. Base cases: a. If we've processed all elements (i = 0): i. If target = 0 and arr[0] = 0, return 2 (we can either include or exclude the 0). ii. If target = 0 or target = arr[0], return 1. iii. Otherwise, return 0. 7. Example with n = 4, d = 1, arr = [1, 1, 2, 3]: totalSum = 7, s2 = (totalSum + d) / 2 = (7 + 1) / 2 = 4. We need to count the number of subsets with sum 4. Process through the recursive solution with memoization... Final result: 3 ways to partition the array with difference 1: ({1,1,2}, {3}), ({1,3}, {1,2}), ({3,1}, {1,2}). 8. Time Complexity: O(n * s2) where n is the number of elements and s2 is the calculated target sum. 9. Space Complexity: O(n * s2) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
n = 4
d = 1
arr = [1, 1, 2, 3]
```

#### Code
```java
public int countPartitions(int n, int d, int[] arr) {
    int totSum = 0;
    for (int num : arr) totSum += num;
    if (totSum - d < 0 || (totSum - d) % 2 == 1) return 0;
    int s2 = (totSum - d) / 2;
    int[][] dp = new int[n][s2 + 1];
    for (int[] row : dp) Arrays.fill(row, -1);
    return countPartitionsHelper(n - 1, s2, arr, dp);
}

private int countPartitionsHelper(int ind, int target, int[] arr, int[][] dp) {
    if (ind == 0) {
        if (target == 0 && arr[0] == 0) return 2;
        if (target == 0 || target == arr[0]) return 1;
        return 0;
    }
    if (dp[ind][target] != -1) return dp[ind][target];
    
    int notTaken = countPartitionsHelper(ind - 1, target, arr, dp);
    int taken = 0;
    if (arr[ind] <= target) {
        taken = countPartitionsHelper(ind - 1, target - arr[ind], arr, dp);
    }
    return dp[ind][target] = notTaken + taken;
}
```

## Subset & Partition Problems

### Partition Equal Subset Sum
#### Description
Check if an array can be split into two subsets with equal sums. It's like dividing a pile of coins into two equal groups. For example, with array [1,5,11,5]: We can partition it into subsets [1,5,5] and [11], both with sum=11, so return true. For array [1,2,3,5]: The sum is 11 (odd), so it cannot be partitioned into equal subsets, return false. For array [1,2,3,4]: We can partition it into [1,4] and [2,3], both with sum=5, return true. The key is finding if we can select some numbers that sum to exactly half of the total array sum.

#### Approach
If total sum is odd, return false. Otherwise, check if there's a subset with sum = totalSum/2. Use backward iteration to avoid using elements twice. Steps: 1. The Partition Equal Subset Sum problem asks us to determine whether an array can be divided into two subsets such that the sum of elements in both subsets is equal. 2. This problem can be reduced to the Subset Sum problem: if the total sum of the array is odd, it's impossible to divide it into two equal parts. If it's even, we need to find if there exists a subset with sum equal to half of the total sum. 3. The key steps in the approach are: a. Calculate the total sum of all elements in the array. b. If the total sum is odd, return false immediately (can't have two equal partitions). c. Set our target sum as totalSum/2. d. Use dynamic programming to determine if there's a subset with sum equal to target. 4. We use a bottom-up approach with a 1D boolean dp array: a. dp[i] represents whether it's possible to form a subset with sum i. b. Initialize dp[0] = true (it's always possible to form a subset with sum 0 by not taking any elements). c. For each element num in the array: i. Iterate backwards from the target to num. ii. For each sum i, if dp[i-num] is true (meaning we can form a subset with sum i-num), then dp[i] becomes true (we can form a subset with sum i by adding the current element). 5. The backward iteration in the inner loop is crucial to avoid counting an element multiple times in the same subset. 6. Example with nums = [1, 5, 11, 5]: a. Total sum = 22, which is even. Target = 11. b. Initialize dp = [true, false, false, ..., false] of size 12. c. Process 1: dp[1] = dp[0] = true, dp = [true, true, false, ..., false]. d. Process 5: dp[5] = dp[0] = true, dp[6] = dp[1] = true, ..., dp = [true, true, false, false, false, true, true, ...]. e. Process 11: dp[11] = dp[0] = true, dp = [..., true]. f. Final dp[11] = true, so return true. 7. Time Complexity: O(n * target) where n is the number of elements and target is half of the total sum. 8. Space Complexity: O(target) for the dp array.

#### Default Input
```
nums = [1, 5, 11, 5]
```

#### Code
```java
public boolean partitionEqualSubsetSum(int[] nums) {
    int sum = 0;
    for (int num : nums) {
        sum += num;
    }
    if (sum % 2 != 0) return false;
    int target = sum / 2;
    boolean[] dp = new boolean[target + 1];
    dp[0] = true;
    for (int num : nums) {
        for (int i = target; i >= num; i--) {
            dp[i] = dp[i] || dp[i - num];
        }
    }
    return dp[target];
}
```

### Equal Partition Sum
#### Description
Check if an array can be split into two subsets with equal sums. Same as Partition Equal Subset Sum but using 2D DP instead of 1D. For example, with array [1,5,11,5]: We can partition it into subsets [1,5,5] and [11], both with sum=11, so return true. For array [1,2,3,5]: The sum is 11 (odd), so it cannot be partitioned into equal subsets, return false. For array [1,2,3,4]: We can partition it into [1,4] and [2,3], both with sum=5, return true. The key is finding if we can select some numbers that sum to exactly half of the total array sum.

#### Approach
If total sum is odd, return false. Otherwise, check if there's a subset with sum = totalSum/2 using 2D DP. Steps: 1. The Equal Partition Sum problem asks us to determine whether an array can be divided into two subsets such that the sum of elements in both subsets is equal. 2. This problem can be reduced to the Subset Sum problem: if the total sum of the array is odd, it's impossible to divide it into two equal parts. If it's even, we need to find if there exists a subset with sum equal to half of the total sum. 3. The key steps in the approach are: a. Calculate the total sum of all elements in the array. b. If the total sum is odd, return false immediately (can't have two equal partitions). c. Set our target sum as totalSum/2. d. Use dynamic programming to determine if there's a subset with sum equal to target. 4. We use a bottom-up dynamic programming approach: a. Create a 2D boolean array dp[n][target+1] where dp[i][j] represents whether it's possible to form a subset with sum j using the first i+1 elements of the array. b. Initialize dp[i][0] = true for all i (it's always possible to form a subset with sum 0 by not taking any elements). c. Initialize dp[0][arr[0]] = true if arr[0] <= target (we can form a subset with sum arr[0] by taking the first element). d. For each element i from 1 to n-1 and each possible sum j from 1 to target: i. dp[i][j] = dp[i-1][j] (not taking the current element) OR dp[i-1][j-arr[i]] (taking the current element, if j >= arr[i]). 5. The final answer is dp[n-1][target], which tells us if it's possible to form a subset with sum equal to half of the total sum using all elements. 6. Example with arr = [1, 5, 11, 5], n = 4: Total sum = 22, which is even. Target = 11. Initialize dp array with dp[i][0] = true for all i, and dp[0][1] = true. Fill the dp table according to the recurrence relation. The final result is dp[3][11] = true, which means it's possible to form a subset with sum 11. The two subsets would be {1, 5, 5} and {11}, both with sum 11. 7. Time Complexity: O(n * target) where n is the number of elements and target is half of the total sum. 8. Space Complexity: O(n * target) for the dp array.

#### Default Input
```
n = 4
arr = [1, 5, 11, 5]
```

#### Code
```java
public boolean equalPartition(int n, int[] arr) {
    int totSum = 0;
    for (int num : arr) totSum += num;
    if (totSum % 2 == 1) return false;
    int target = totSum / 2;
    boolean[][] dp = new boolean[n][target + 1];
    for (int i = 0; i < n; i++) dp[i][0] = true;
    if (arr[0] <= target) dp[0][arr[0]] = true;
    for (int ind = 1; ind < n; ind++) {
        for (int cap = 1; cap <= target; cap++) {
            boolean notTaken = dp[ind - 1][cap];
            boolean taken = false;
            if (arr[ind] <= cap) taken = dp[ind - 1][cap - arr[ind]];
            dp[ind][cap] = notTaken || taken;
        }
    }
    return dp[n - 1][target];
}
```

### Is Subset Sum
#### Description
Check if there's a subset of the array that sums to exactly the target. It's like checking if you can pick some numbers to reach a specific total. For example, with array [3,34,4,12,5] and target sum 9: We could try {3,4,2} = 9 (not possible as 2 isn't in array), or {3,5,1} = 9 (not possible), or {4,5} = 9 (this works!). Therefore, there exists at least one subset (namely [4,5]) whose sum equals the target 9. Similarly, for target 10, no subset would sum to exactly 10, so we would return false.

#### Approach
Use 2D DP: dp[i][j] = can we form sum j using first i elements? For each element, decide: take it or leave it. Steps: 1. The Is Subset Sum problem asks us to determine whether there exists a subset of the given array whose sum equals the target sum. 2. This is a classic dynamic programming problem that can be solved using a bottom-up approach. 3. We use a 2D boolean array dp[n][sum+1] where dp[i][j] represents whether it's possible to form a subset with sum j using the first i+1 elements of the array. 4. The key steps in the approach are: a. Initialize dp[i][0] = true for all i (it's always possible to form sum 0 by not taking any elements). b. Initialize dp[0][arr[0]] = true if arr[0] <= sum (we can form sum arr[0] by taking just the first element). c. For each element i from 1 to n-1 and each possible sum j from 1 to sum: i. dp[i][j] = dp[i-1][j] (not taking the current element) OR dp[i-1][j-arr[i]] (taking the current element, if j >= arr[i]). 5. The final answer is dp[n-1][sum], which tells us if it's possible to form a subset with the target sum using the given array. 6. Example with n = 5, arr = [3, 34, 4, 12, 5], sum = 9: Initialize dp array with dp[i][0] = true for all i, and dp[0][3] = true (since 3 is the first element and 3 <= 9). Process the elements one by one: For element 34 at index 1: dp[1][j] = dp[0][j] OR dp[0][j-34] (if j >= 34). Since 34 > 9, dp[1][j] = dp[0][j] for all j <= 9. For element 4 at index 2: dp[2][j] = dp[1][j] OR dp[1][j-4] (if j >= 4). Now dp[2][3] = true (from dp[1][3]), dp[2][4] = true (from dp[1][4] = false OR dp[1][0] = true), and so on. Continue for the remaining elements... The final result is dp[4][9] = true, which means it's possible to form a subset with sum 9. Indeed, the subset {4, 5} has a sum of 9. 7. Time Complexity: O(n * sum) where n is the number of elements and sum is the target sum. 8. Space Complexity: O(n * sum) for the dp array.

#### Default Input
```
n = 5
arr = [3, 34, 4, 12, 5]
sum = 9
```

#### Code
```java
public boolean isSubsetSum(int n, int[] arr, int sum) {
    boolean[][] dp = new boolean[n][sum + 1];
    for (int i = 0; i < n; i++) dp[i][0] = true;
    if (arr[0] <= sum) dp[0][arr[0]] = true;
    for (int ind = 1; ind < n; ind++) {
        for (int target = 1; target <= sum; target++) {
            boolean notTaken = dp[ind - 1][target];
            boolean taken = false;
            if (arr[ind] <= target) taken = dp[ind - 1][target - arr[ind]];
            dp[ind][target] = notTaken || taken;
        }
    }
    return dp[n - 1][sum];
}
```

## Grid & Matrix DP

### Minimum Falling Path Sum
#### Description
Find the minimum sum path from top to bottom of a matrix. You can move down-left, straight down, or down-right. It's like finding the cheapest route down a grid. For example, with matrix [[2,1,3],[6,5,4],[7,8,9]]: Starting from 1 in the first row, we can move to 5 in second row (straight down), then to 7 in last row (diagonal left), giving path sum 1+5+7=13. Or starting from 2, we can go to 5 then 7 for sum 14. After trying all possible paths, we find that starting from 1→5→7 gives the minimum sum of 13.

#### Approach
For each cell, the minimum path sum is its value plus the minimum from the three cells above it. Work from top to bottom. Steps: 1. The Minimum Falling Path Sum problem asks us to find the minimum sum path from the top row to the bottom row of a matrix, where at each step we can move diagonally down-left, straight down, or diagonally down-right. 2. We use a top-down dynamic programming approach with memoization to solve this problem efficiently: a. Define dp[i][j] as the minimum falling path sum ending at position (i, j) in the matrix. b. For each position (i, j), we need to consider three possible previous positions: (i-1, j-1), (i-1, j), and (i-1, j+1), if they are valid. c. The minimum path sum ending at (i, j) is the value at matrix[i][j] plus the minimum of the path sums from these three previous positions. 3. The recurrence relation is: dp[i][j] = matrix[i][j] + min(dp[i-1][j-1], dp[i-1][j], dp[i-1][j+1]). 4. The base cases are: a. For the first row (i = 0), dp[0][j] = matrix[0][j] for all valid j. b. For out-of-bounds positions (j < 0 or j >= n), we return a very large value (like 10^9) to ensure these paths are not considered. 5. To find the overall minimum falling path sum, we compute the minimum path sum ending at each position in the last row and take the minimum among them. 6. Example with matrix = [[2,1,3],[6,5,4],[7,8,9]]: Starting from the bottom row, we calculate minimum paths for each position. For position (2,0): Value is 7, minimum path from above is min(matrix[1][0], matrix[1][1]) = min(6, 5) = 5, so dp[2][0] = 7 + 5 = 12. For position (2,1): Value is 8, minimum path from above is min(matrix[1][0], matrix[1][1], matrix[1][2]) = min(6, 5, 4) = 4, so dp[2][1] = 8 + 4 = 12. For position (2,2): Value is 9, minimum path from above is min(matrix[1][1], matrix[1][2]) = min(5, 4) = 4, so dp[2][2] = 9 + 4 = 13. The minimum falling path sum is min(12, 12, 13) = 12. 7. Time Complexity: O(n²) where n is the size of the n×n matrix. 8. Space Complexity: O(n²) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
matrix = [[2, 1, 3], [6, 5, 4], [7, 8, 9]]
```

#### Code
```java
public int minFallingPathSum(int[][] matrix) {
    int n = matrix.length;
    int[][] dp = new int[n][n];
    for (int[] row : dp) Arrays.fill(row, -1);
    int minSum = Integer.MAX_VALUE;
    for (int j = 0; j < n; j++) {
        minSum = Math.min(minSum, minFallingPathSumHelper(n - 1, j, matrix, dp));
    }
    return minSum;
}

private int minFallingPathSumHelper(int i, int j, int[][] matrix, int[][] dp) {
    if (j < 0 || j >= matrix[0].length) return (int)(1e9);
    if (i == 0) return matrix[0][j];
    if (dp[i][j] != -1) return dp[i][j];
    
    int up = matrix[i][j] + minFallingPathSumHelper(i - 1, j, matrix, dp);
    int leftDiagonal = matrix[i][j] + minFallingPathSumHelper(i - 1, j - 1, matrix, dp);
    int rightDiagonal = matrix[i][j] + minFallingPathSumHelper(i - 1, j + 1, matrix, dp);
    
    return dp[i][j] = Math.min(up, Math.min(leftDiagonal, rightDiagonal));
}
```

### Matrix Chain Multiplication
#### Description
Find the minimum cost to multiply a chain of matrices. The order matters - like deciding where to put parentheses. For example, given dimensions [40,20,30,10,30], we have matrices A(40×20), B(20×30), C(30×10), and D(10×30). To multiply them, we can choose different orders: ((A×B)×C)×D, (A×(B×C))×D, etc. Each multiplication operation (P×Q)×R requires p×q×r scalar multiplications where p is rows of first matrix, q is columns of first/rows of second, and r is columns of second matrix. Trying all possible multiplication orders, we find the optimal sequence that minimizes total scalar multiplications.

#### Approach
For each range of matrices, try all possible split points and pick the one that minimizes cost. Steps: 1. The Matrix Chain Multiplication problem asks us to find the most efficient way to multiply a chain of matrices to minimize the total number of scalar multiplications. 2. For matrix multiplication, the dimensions are crucial: a matrix of dimensions p×q can be multiplied with a matrix of dimensions q×r to result in a p×r matrix, requiring p*q*r scalar multiplications. 3. Given an array of dimensions where matrices A_i has dimensions arr[i-1] × arr[i], we need to determine the optimal order of multiplication to minimize the total number of operations. 4. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the minimum number of scalar multiplications needed to compute the matrix product from matrix i to matrix j. b. For each range [i, j], we try all possible places to split the chain, and choose the one that minimizes the total cost. c. The cost for a split at position k is the cost of multiplying the matrices from i to k, plus the cost of multiplying the matrices from k+1 to j, plus the cost of multiplying these two resulting matrices. 5. The recurrence relation is: dp[i][j] = min(dp[i][k] + dp[k+1][j] + arr[i-1]*arr[k]*arr[j]) for all k from i to j-1. 6. The base case is when i equals j, meaning we have a single matrix, so dp[i][j] = 0 (no multiplication needed). 7. Example with arr = [40, 20, 30, 10, 30]: We have 4 matrices: A(40×20), B(20×30), C(30×10), D(10×30). For dp[1][4] (multiplying all matrices), we consider all possible splits: Split at k=1: cost = dp[1][1] + dp[2][4] + 40*20*30 = 0 + min cost of BCD + 24000. Split at k=2: cost = dp[1][2] + dp[3][4] + 40*30*30 = min cost of AB + min cost of CD + 36000. Split at k=3: cost = dp[1][3] + dp[4][4] + 40*10*30 = min cost of ABC + 0 + 12000. Calculate each subproblem recursively with memoization. The minimum number of scalar multiplications is 26000. 8. Time Complexity: O(n³) where n is the number of matrices. 9. Space Complexity: O(n²) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
arr = [40, 20, 30, 10, 30]
```

#### Code
```java
public int matrixChainMultiplication(int[] arr) {
    int n = arr.length;
    int[][] dp = new int[n][n];
    for (int[] row : dp) Arrays.fill(row, -1);
    return matrixChainMultiplicationHelper(1, n - 1, arr, dp);
}

private int matrixChainMultiplicationHelper(int i, int j, int[] arr, int[][] dp) {
    if (i == j) return 0;
    if (dp[i][j] != -1) return dp[i][j];
    
    int mini = Integer.MAX_VALUE;
    for (int k = i; k < j; k++) {
        int steps = arr[i - 1] * arr[k] * arr[j] + 
                   matrixChainMultiplicationHelper(i, k, arr, dp) + 
                   matrixChainMultiplicationHelper(k + 1, j, arr, dp);
        mini = Math.min(mini, steps);
    }
    return dp[i][j] = mini;
}
```

## Interval & Optimal Ordering DP (O(n^3))

### Rod Cutting
#### Description
Cut a rod into pieces to maximize profit. Each length has a price, and you can cut the rod however you want. It's like the unbounded knapsack - you can use each piece length multiple times. For example, with prices [2,5,7,8,10] for lengths 1 to 5: If we have a rod of length 5, we could cut it as [1,1,1,1,1] for value 10 (5×2), or [2,3] for value 12 (5+7), or [5] for value 10, etc. After trying all possible cutting combinations, we find that cutting it into lengths of 2 and 3 (price[1] + price[2] = 5 + 7) gives the maximum value of 12.

#### Approach
For each rod length, try all possible first cuts and pick the one that maximizes profit. Steps: 1. The Rod Cutting problem asks us to find the maximum profit that can be obtained by cutting a rod of length n into smaller pieces. 2. We're given a price array where price[i-1] represents the value of a rod piece of length i. 3. This is actually a variation of the Unbounded Knapsack problem, where: a. The items are the rod pieces of different lengths. b. The weights are the lengths of the pieces. c. The values are the prices of the pieces. d. The capacity is the total rod length n. e. We can use each piece length multiple times (unbounded). 4. We use a bottom-up dynamic programming approach with a 1D array: a. Create a DP array dp[] of size n+1 where dp[i] represents the maximum profit that can be obtained from a rod of length i. b. Initialize dp[0] = 0 (base case: no profit from a rod of length 0). c. For each possible rod length i from 1 to n: i. Consider all possible ways to cut the rod into two pieces: one piece of length j (1 to i) and the remaining piece. ii. The profit would be price[j-1] (for the piece of length j) plus dp[i-j] (the maximum profit from the remaining piece). iii. Choose the maximum profit among all possible cuts. 5. The recurrence relation is: dp[i] = max(dp[i], price[j-1] + dp[i-j]) for all j from 1 to i. 6. Example with price = [2, 5, 7, 8, 10] and n = 5: Initialize dp = [0, 0, 0, 0, 0, 0]. For i = 1: j = 1: dp[1] = max(0, 2 + dp[0]) = 2. For i = 2: j = 1: dp[2] = max(0, 2 + dp[1]) = 4. j = 2: dp[2] = max(4, 5 + dp[0]) = 5. And so on... The final answer is dp[5] = 12. 7. Time Complexity: O(n²) where n is the length of the rod. 8. Space Complexity: O(n) for the dp array.

#### Default Input
```
price = [2, 5, 7, 8, 10]
n = 5
```

#### Code
```java
public int rodCutting(int[] price, int n) {
    int[] dp = new int[n + 1];
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            dp[i] = Math.max(dp[i], price[j - 1] + dp[i - j]);
        }
    }
    return dp[n];
}
```

### Minimum Cost to Cut Stick
#### Description
Cut a stick at specified positions to minimize total cost. Each cut costs the length of the stick being cut. The order matters - it's like Matrix Chain Multiplication but for cuts. For example, with a stick of length 7 and cuts at positions [1,3,4,5]: First cutting at position 3 costs 7, creating pieces [0-3] and [3-7]. Then cutting at 1 costs 3, and cutting at 4 costs 4, and finally at 5 costs 2. The total cost is 16. Different cutting orders give different total costs, and we need to find the minimum possible total cost.

#### Approach
Think backwards: which cut should be made last in each range? For each range, try each cut as the last one and pick the cheapest. Steps: 1. The Minimum Cost to Cut Stick problem asks us to find the minimum cost to cut a stick of length n at specified positions. 2. The cost of making a cut is equal to the length of the stick being cut. After a cut, the stick is split into two smaller sticks, and we can make more cuts on these smaller sticks. 3. This problem is similar to the Matrix Chain Multiplication problem in that we need to find the optimal order of operations (cuts) to minimize the total cost. 4. The key insight is to consider which cut should be made last rather than first, which makes the dynamic programming approach more straightforward. 5. We use a top-down dynamic programming approach with memoization: a. First, we add the endpoints (0 and n) to the list of cuts and sort the list. b. Define dp[i][j] as the minimum cost to cut the stick from position newCuts[i] to position newCuts[j]. c. For each range [i, j], we try each cut position k between i and j, and choose the one that minimizes the total cost. d. The cost of making the cuts in the range [i, j] with cut at position k includes: i. The cost of making all cuts in the range [i, k-1] (to the left of k). ii. The cost of making all cuts in the range [k+1, j] (to the right of k). iii. The cost of making the cut at position k itself, which is the length of the current stick (newCuts[j+1] - newCuts[i-1]). 6. The recurrence relation is: dp[i][j] = min(dp[i][k-1] + dp[k+1][j] + (newCuts[j+1] - newCuts[i-1])) for all k from i to j. 7. The base case is when i > j, meaning there are no cuts to be made in this range, so dp[i][j] = 0. 8. Example with n = 7, cuts = [1, 3, 4, 5]: We add endpoints and sort: newCuts = [0, 1, 3, 4, 5, 7]. For dp[1][4] (making all cuts), we try each cut position k from 1 to 4. For k=1: cost = dp[1][0] + dp[2][4] + (newCuts[5] - newCuts[0]) = 0 + min cost of making cuts at positions 3,4,5 + 7. Similarly for k=2, k=3, k=4... Calculate each subproblem recursively with memoization. The minimum cost to make all the cuts is 16. 9. Time Complexity: O(c³) where c is the number of cuts. 10. Space Complexity: O(c²) for the dp array, plus O(c) for the recursion stack in the worst case.

#### Default Input
```
n = 7
cuts = [1, 3, 4, 5]
```

#### Code
```java
public int minCost(int n, int[] cuts) {
    int c = cuts.length;
    int[] newCuts = new int[c + 2];
    newCuts[0] = 0;
    newCuts[c + 1] = n;
    for (int i = 0; i < c; i++) {
        newCuts[i + 1] = cuts[i];
    }
    Arrays.sort(newCuts);
    int[][] dp = new int[c + 2][c + 2];
    for (int[] row : dp) Arrays.fill(row, -1);
    return minCostHelper(1, c, newCuts, dp);
}

private int minCostHelper(int i, int j, int[] cuts, int[][] dp) {
    if (i > j) return 0;
    if (dp[i][j] != -1) return dp[i][j];
    
    int mini = Integer.MAX_VALUE;
    for (int ind = i; ind <= j; ind++) {
        int cost = cuts[j + 1] - cuts[i - 1] + 
                  minCostHelper(i, ind - 1, cuts, dp) + 
                  minCostHelper(ind + 1, j, cuts, dp);
        mini = Math.min(mini, cost);
    }
    return dp[i][j] = mini;
}
```

## String Matching & Miscellaneous

### Minimum Insertions to Make Palindrome
#### Description
Find the minimum number of characters to insert to make a string a palindrome. It's like adding letters to make it read the same forwards and backwards. For example, with string 'mbadm': We can insert 'a' between 'b' and 'd' to get 'mbabadm' (2 insertions), or insert 'b' after 'd' to get 'mbadmbm' (2 insertions), or insert 'a' after 'b' to get 'mbadabm' (1 insertion). After trying all possibilities, we find that inserting just one character 'a' to get 'mbadabm' is optimal, giving us minimum 1 insertion needed.

#### Approach
If ends match, no insertion needed for those characters. If ends differ, insert one of them and solve for the smaller substring. Steps: 1. The Minimum Insertions to Make Palindrome problem asks us to find the minimum number of characters that need to be inserted into a string to make it a palindrome. 2. This problem can be approached using dynamic programming by considering all possible substrings and determining the minimum insertions needed for each. 3. The key insight is that for any substring s[i...j]: a. If the characters at both ends are the same (s[i] == s[j]), then the minimum insertions needed is the same as for s[i+1...j-1]. b. If the characters at the ends are different, we have two choices: i. Insert the character s[i] at position j+1 and solve for s[i+1...j]. ii. Insert the character s[j] at position i and solve for s[i...j-1]. We take the minimum of these two options and add 1 for the insertion made. 4. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as the minimum number of insertions needed to make the substring s[i...j] a palindrome. b. The recurrence relation is: If s[i] == s[j]: dp[i][j] = dp[i+1][j-1]. Otherwise: dp[i][j] = 1 + min(dp[i+1][j], dp[i][j-1]). 5. Base cases: a. When i > j, we have an empty substring, so dp[i][j] = 0. b. When i == j, we have a single character, which is already a palindrome, so dp[i][j] = 0. 6. Example with s = "mbadm": For substring "m" (i=0, j=0): Already a palindrome, dp[0][0] = 0. For substring "mb" (i=0, j=1): Characters differ, dp[0][1] = 1 + min(dp[1][1], dp[0][0]) = 1 + min(0, 0) = 1. We need to insert 'b' before 'm' or 'm' after 'b'. For the entire string "mbadm" (i=0, j=4): Characters match, dp[0][4] = dp[1][3] = minimum insertions for "bad" = 1. The minimum number of insertions needed is 1 (inserting 'a' to get "mbadabm" or 'd' to get "mbadmbadm"). 7. Time Complexity: O(n²) where n is the length of the string. 8. Space Complexity: O(n²) for the dp array, plus O(n) for the recursion stack in the worst case.

#### Default Input
```
s = mbadm
```

#### Code
```java
public int minInsertions(String s) {
    int n = s.length();
    int[][] dp = new int[n][n];
    for (int[] row : dp) Arrays.fill(row, -1);
    return minInsertionsHelper(0, n - 1, s, dp);
}

private int minInsertionsHelper(int i, int j, String s, int[][] dp) {
    if (i >= j) return 0;
    if (dp[i][j] != -1) return dp[i][j];
    
    if (s.charAt(i) == s.charAt(j)) {
        return dp[i][j] = minInsertionsHelper(i + 1, j - 1, s, dp);
    }
    return dp[i][j] = 1 + Math.min(minInsertionsHelper(i + 1, j, s, dp), 
                                  minInsertionsHelper(i, j - 1, s, dp));
}
```

### Wildcard Pattern Matching
#### Description
Check if a string matches a pattern with wildcards. '?' matches any single character, '*' matches zero or more characters. It's like pattern matching with flexible rules. For example, with pattern='a*b?c' and string='aabxc': The 'a' matches directly, '*' can match 'a', 'b' matches directly, '?' matches 'x', and 'c' matches directly, so the string matches the pattern. For pattern='a*b?c' and string='abc', it doesn't match because '?' needs exactly one character but finds none between 'b' and 'c'.

#### Approach
Match characters one by one. If they match or pattern has '?', continue. If pattern has '*', it can match zero or more characters - try both options. Steps: 1. The Wildcard Pattern Matching problem asks us to determine if a string matches a pattern containing wildcards. The wildcards are: a. '?' which matches any single character. b. '*' which matches any sequence of characters (including the empty sequence). 2. This problem is well-suited for dynamic programming, as we need to make decisions at each character position that depend on previous decisions. 3. We use a top-down dynamic programming approach with memoization: a. Define dp[i][j] as a boolean value (represented as 0 or 1) indicating whether the substring pattern[0...i] matches the substring str[0...j]. b. We start from the end of both strings and work backwards. 4. The recurrence relation considers several cases: a. If both strings are empty (i < 0 and j < 0), return 1 (match). b. If the pattern is empty but the string is not (i < 0 and j >= 0), return 0 (no match). c. If the string is empty but the pattern is not (j < 0 and i >= 0), return 1 only if all remaining pattern characters are '*' (since '*' can match an empty sequence). d. If the current characters match or the pattern has a '?' at position i, then dp[i][j] = dp[i-1][j-1]. e. If the pattern has a '*' at position i, then dp[i][j] = dp[i-1][j] | dp[i][j-1]. i. dp[i-1][j]: '*' matches no characters (we move to the next pattern character). ii. dp[i][j-1]: '*' matches one or more characters (we keep the '*' and move to the next string character). f. Otherwise, return 0 (no match). 5. Example with pattern = "a*b?c" and str = "aabxc": Starting from the end (i = 4, j = 4): pattern[4] = 'c', str[4] = 'c', they match, so check dp[3][3]. pattern[3] = '?', which matches any character, so check dp[2][2]. pattern[2] = 'b', str[2] = 'b', they match, so check dp[1][1]. pattern[1] = '*', which can match any sequence, we need to check both dp[0][1] and dp[1][0]. One of these paths will lead to a match. The result is true. 6. Time Complexity: O(n * m) where n is the length of the pattern and m is the length of the string. 7. Space Complexity: O(n * m) for the dp array, plus O(n + m) for the recursion stack in the worst case.

#### Default Input
```
pattern = a*b?c
str = aabxc
```

#### Code
```java
public boolean wildcard(String pattern, String str) {
    int n = pattern.length();
    int m = str.length();
    int[][] dp = new int[n][m];
    for (int[] row : dp) Arrays.fill(row, -1);
    return wildcardHelper(n - 1, m - 1, pattern, str, dp) == 1;
}

private int wildcardHelper(int i, int j, String pattern, String str, int[][] dp) {
    if (i < 0 && j < 0) return 1;
    if (i < 0 && j >= 0) return 0;
    if (j < 0 && i >= 0) {
        for (int ii = 0; ii <= i; ii++) {
            if (pattern.charAt(ii) != '*') return 0;
        }
        return 1;
    }
    if (dp[i][j] != -1) return dp[i][j];
    
    if (pattern.charAt(i) == str.charAt(j) || pattern.charAt(i) == '?') {
        return dp[i][j] = wildcardHelper(i - 1, j - 1, pattern, str, dp);
    }
    if (pattern.charAt(i) == '*') {
        return dp[i][j] = wildcardHelper(i - 1, j, pattern, str, dp) | 
                         wildcardHelper(i, j - 1, pattern, str, dp);
    }
    return dp[i][j] = 0;
}
```

