# Greedy Algorithms Developer Handbook

## Maximum Number of Meetings

### Description
Find the maximum number of meetings you can schedule in one room without overlaps. It's like booking as many appointments as possible. For example, given start times [1,3,0,5,8,5] and end times [2,4,6,7,9,9], the maximum number of meetings possible is 4, by selecting meetings (1,2), (3,4), (5,7), and (8,9). For another example, with start times [1,0,3,8,5,8] and end times [2,6,4,9,7,9], we can schedule 3 meetings: (1,2), (3,4), and (5,7). The challenge is to efficiently select meetings to maximize the count, considering that meetings cannot overlap (one meeting must end before the next can begin) and a meeting must be either fully included or excluded.

### Approach
Sort meetings by end time. Always pick the meeting that ends earliest. This leaves more time for other meetings. Steps: 1. This problem requires finding the maximum number of meetings that can be scheduled without overlaps. 2. The greedy approach selects meetings that end earliest, allowing us to accommodate as many meetings as possible. 3. Steps of the algorithm: a. Create a list of meetings with their start and end times. b. Sort the meetings by their end times in ascending order. c. Initialize the count of meetings to 1 (select the first meeting that ends earliest). d. For each subsequent meeting, check if its start time is greater than the end time of the previously selected meeting: If yes, select this meeting and update the current end time. If no, skip this meeting as it overlaps with the previously selected one. 4. The sorting by end time is the key greedy choice - by selecting meetings that end earliest, we maximize the available time for future meetings. 5. The algorithm works because once we select a meeting, we only need to know its end time to check for overlaps with future meetings. 6. Time Complexity: O(n log n) where n is the number of meetings, dominated by the sorting operation. 7. Space Complexity: O(n) for storing the meetings list with start and end times.

### Default Input
```
start = [1, 3, 0, 5, 8, 5]
end = [2, 4, 6, 7, 9, 9]
```

### Code
```java
public int maxMeetings(int[] start, int[] end) {
    int n = start.length;
    List<int[]> meetings = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        meetings.add(new int[]{start[i], end[i]});
    }
    Collections.sort(meetings, (a, b) -> Integer.compare(a[1], b[1]));
    int limit = meetings.get(0)[1];
    int count = 1;
    for (int i = 1; i < n; i++) {
        if (meetings.get(i)[0] > limit) {
            limit = meetings.get(i)[1];
            count++;
        }
    }
    return count;
}
```

## Maximum Non-Overlapping Intervals

### Description
Find the maximum number of non-overlapping intervals you can pick. It's like selecting as many time slots as possible without conflicts. For example, given intervals [[1,2],[2,3],[3,4],[1,3]], the maximum number of non-overlapping intervals is 3, by selecting [1,2], [2,3], and [3,4]. Another example: for intervals [[1,4],[4,5],[2,3],[3,6]], we can select 2 non-overlapping intervals: [2,3] and [4,5]. The goal is to select intervals such that no two selected intervals overlap (their time ranges don't intersect) and to maximize the number of intervals that can be selected.

### Approach
Sort intervals by end time. Pick intervals that end earliest first. This maximizes how many you can fit. Steps: 1. This problem requires finding the maximum number of non-overlapping intervals from a given set of intervals. 2. Similar to the maximum meetings problem, the greedy approach selects intervals that end earliest. 3. Steps of the algorithm: a. Check if the list of intervals is empty; if so, return 0. b. Sort the intervals by their end times in ascending order. c. Initialize the count of selected intervals to 1 (select the first interval that ends earliest). d. Keep track of the end time of the last selected interval. e. For each subsequent interval, check if its start time is greater than or equal to the end time of the previously selected interval: If yes, select this interval, increment the count, and update the current end time. If no, skip this interval as it overlaps with the previously selected one. 4. The greedy choice of selecting intervals by earliest end time ensures we have the maximum time available for future intervals. 5. This approach is optimal because for any set of mutually non-overlapping intervals, we can replace the first interval with the one that ends earliest without reducing the maximum possible count. 6. Time Complexity: O(n log n) where n is the number of intervals, dominated by the sorting operation. 7. Space Complexity: O(1) additional space (excluding the input and output).

### Default Input
```
intervals = [[1, 2], [2, 3], [3, 4], [1, 3]]
```

### Code
```java
public int maxNonOverlappingIntervals(List<List<Integer>> intervals) {
    if (intervals.isEmpty()) return 0;
    intervals.sort((a, b) -> Integer.compare(a.get(1), b.get(1)));
    int count = 1;
    int end = intervals.get(0).get(1);
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals.get(i).get(0) >= end) {
            count++;
            end = intervals.get(i).get(1);
        }
    }
    return count;
}
```

## Insert New Interval

### Description
Insert a new interval into a sorted list and merge any overlaps. It's like adding a new appointment and combining it with overlapping ones. For example, given intervals [[1,3],[6,9]] and new interval [2,5], the result should be [[1,5],[6,9]] because [2,5] overlaps with [1,3]. Another example: for intervals [[1,2],[3,5],[6,7],[8,10],[12,16]] and new interval [4,8], the result should be [[1,2],[3,10],[12,16]] because [4,8] overlaps with [3,5], [6,7], and [8,10], causing them all to merge into a single interval [3,10]. The intervals should remain sorted by start time in the final result.

### Approach
Go through each interval. If it doesn't overlap with the new interval, add it. If it overlaps, merge them. Steps: 1. This problem requires inserting a new interval into a sorted list of non-overlapping intervals and merging if necessary. 2. The approach processes each interval in the original list exactly once, comparing it with the new interval and making decisions based on their relationship. 3. Steps of the algorithm: a. Create a result list to store the final intervals. b. Iterate through each interval in the original list and handle three cases: Case 1: If the current interval ends before the new interval starts (no overlap), add the current interval to the result list. Case 2: If the current interval starts after the new interval ends (no overlap), add the new interval to the result list and update the new interval to be the current interval (we'll add it later). Case 3: If there is an overlap between the current interval and the new interval, merge them by updating the new interval's start and end points to cover both intervals. c. After processing all intervals, add the final version of the new interval to the result list. 4. The key insight is that we handle the insertion of the new interval as we iterate through the original list, rather than first inserting it and then merging intervals. 5. In cases where the new interval needs to be merged with multiple original intervals, the merging happens gradually as we encounter each overlapping interval. 6. Time Complexity: O(n) where n is the number of intervals in the original list. 7. Space Complexity: O(n) for storing the result list.

### Default Input
```
intervals = [[1, 3], [6, 9]]
newInterval = [2, 5]
```

### Code
```java
public List<List<Integer>> insertNewInterval(List<List<Integer>> intervals, List<Integer> newInterval) {
    List<List<Integer>> result = new ArrayList<>();
    for (List<Integer> interval : intervals) {
        if (interval.get(1) < newInterval.get(0)) {
            result.add(interval);
        } else if (interval.get(0) > newInterval.get(1)) {
            result.add(newInterval);
            newInterval = interval;
        } else {
            newInterval.set(0, Math.min(newInterval.get(0), interval.get(0)));
            newInterval.set(1, Math.max(newInterval.get(1), interval.get(1)));
        }
    }
    result.add(newInterval);
    return result;
}
```

## Lemonade Change

### Description
Check if you can give change to every customer at a lemonade stand. Each lemonade costs $5. Customers pay with $5, $10, or $20 bills. It's like running a cash register - you need to have the right bills to make change. For example, with bills [5,5,5,10,20]: The first three customers pay $5 each (no change needed). The fourth pays $10 (need $5 change - we have it). The fifth pays $20 (need $15 change - we can give $10+$5). Return true. If we can't make change for any customer, return false.

### Approach
Keep track of $5 and $10 bills. When giving change, prefer using $10+$5 over three $5 bills. Steps: 1. This problem simulates a lemonade stand where each lemonade costs $5, and customers pay with $5, $10, or $20 bills. 2. The greedy approach is to always use the largest denomination bills first when giving change. 3. Steps of the algorithm: a. Keep track of the number of $5 and $10 bills we have (initially zero). b. For each customer's bill: If they pay with $5: Simply add it to our collection (five++). If they pay with $10: We must give $5 change. If we don't have a $5 bill, return false. Otherwise, give one $5 bill (five--) and add the $10 to our collection (ten++). If they pay with $20: We must give $15 change. The greedy choice is to first try to use one $10 and one $5 bill (preferred), or if that's not possible, use three $5 bills. If neither is possible, return false. 4. The greedy choice is to prefer giving $10 + $5 for change rather than three $5 bills because $5 bills are more versatile (they can be used for both $10 and $20 bills as change). 5. Time Complexity: O(n) where n is the number of customers (length of the bills array). 6. Space Complexity: O(1) as we only use two variables to keep track of the bill counts.

### Default Input
```
bills = [5, 5, 5, 10, 20]
```

### Code
```java
public boolean lemonadeChange(int[] bills) {
    int five = 0, ten = 0;
    for (int bill : bills) {
        if (bill == 5) {
            five++;
        } else if (bill == 10) {
            if (five == 0) return false;
            five--;
            ten++;
        } else { // bill == 20
            if (ten > 0 && five > 0) {
                ten--;
                five--;
            } else if (five >= 3) {
                five -= 3;
            } else {
                return false;
            }
        }
    }
    return true;
}
```

## Minimum Number of Platforms Required

### Description
Find the minimum number of platforms needed at a train station so no train waits. It's like figuring out how many parking spots you need. For example, with arrivals [900, 940, 950, 1100, 1500, 1800] and departures [910, 1200, 1120, 1130, 1900, 2000]: At 9:00 AM, train 1 arrives (need 1 platform). At 9:10 AM, train 1 departs. At 9:40 AM, train 2 arrives (need 1 platform). At 9:50 AM, train 3 arrives (need 2 platforms). The maximum platforms needed at any time is the answer.

### Approach
Sort arrivals and departures separately. Track how many trains are at the station at each moment. Steps: 1. This problem requires finding the minimum number of platforms needed at a railway station so that no train has to wait. 2. The key insight is that the number of platforms needed at any time is equal to the number of trains present at the station at that time. 3. Steps of the algorithm: a. Sort the arrival times array in ascending order. b. Sort the departure times array in ascending order (independent of arrival array). c. Use two pointers, i for arrivals and j for departures, both starting at the beginning of their respective arrays. d. Initialize platform count to 1 (for the first train) and maximum platforms to 1. e. Compare the current arrival and departure times: If a train arrives before or at the same time as the earliest departure (arr[i] <= dep[j]), a new platform is needed (platforms++) and move to the next arrival (i++). If a departure happens before any new arrival (arr[i] > dep[j]), a platform becomes available (platforms--) and move to the next departure (j++). Update the maximum number of platforms needed at any point. 4. This approach works because we're processing all events (arrivals and departures) in chronological order. 5. After sorting, we've decoupled arrivals from departures, but we maintain the correct count of trains at the station. 6. Time Complexity: O(n log n) where n is the number of trains, dominated by the sorting operations. 7. Space Complexity: O(1) additional space (excluding the input and output).

### Default Input
```
arr = [900, 940, 950, 1100, 1500, 1800]
dep = [910, 1200, 1120, 1130, 1900, 2000]
n = 6
```

### Code
```java
public int findPlatform(int[] arr, int[] dep, int n) {
    Arrays.sort(arr);
    Arrays.sort(dep);
    int platforms = 1;
    int maxPlatforms = 1;
    int i = 1, j = 0;
    while (i < n && j < n) {
        if (arr[i] <= dep[j]) {
            platforms++;
            i++;
        } else {
            platforms--;
            j++;
        }
        maxPlatforms = Math.max(maxPlatforms, platforms);
    }
    return maxPlatforms;
}
```

## Maximum Cookies for Students

### Description
Find the maximum number of students who can get cookies. Each student has a greed factor (minimum cookie size they want). Each cookie has a size. It's like matching kids with cookies - give the smallest cookie that satisfies each student. For example, with greed factors [1,2,3] and cookie sizes [1,1]: Student 1 (greed=1) gets cookie 1 (size=1). Student 2 (greed=2) can't get cookie 2 (size=1 is too small). So only 1 student is satisfied. The goal is to maximize satisfied students.

### Approach
Sort students by greed factor and cookies by size. Match smallest sufficient cookie to smallest greed factor. Steps: 1. This problem involves distributing cookies to students, where each student has a greed factor g[i] and each cookie has a size s[j]. 2. A student is content if they receive a cookie that is at least as large as their greed factor. 3. The goal is to maximize the number of content students. 4. The greedy approach is to match the smallest sufficient cookie with the student having the smallest greed factor. 5. Steps of the algorithm: a. Sort both the greed factors array (g) and the cookie sizes array (s) in ascending order. b. Use two pointers, i for students and j for cookies, both starting at the beginning of their respective arrays. c. For each cookie: If the current cookie size is sufficient for the current student (s[j] >= g[i]), assign it to that student, increment the content student count, and move to the next student (i++). Always move to the next cookie (j++) after each comparison. 6. The key insight is that there's no advantage in giving a student a cookie much larger than their greed factor when that cookie could potentially satisfy another student with a larger greed factor. 7. By starting with the student with the smallest greed factor, we ensure we use cookies efficiently. 8. Time Complexity: O(n log n + m log m) where n is the number of students and m is the number of cookies, dominated by the sorting operations. 9. Space Complexity: O(1) additional space (excluding the input and output).

### Default Input
```
g = [1, 2, 3]
s = [1, 1]
```

### Code
```java
public int findMaximumCookieStudents(int[] g, int[] s) {
    Arrays.sort(g);
    Arrays.sort(s);
    int i = 0, j = 0;
    int count = 0;
    while (i < g.length && j < s.length) {
        if (s[j] >= g[i]) {
            count++;
            i++;
        }
        j++;
    }
    return count;
}
```

## Can Jump to Last Index

### Description
Check if you can jump from the first index to the last index. Each number tells you the maximum jump length from that position. It's like checking if you can cross a river by jumping on stones. For example, with nums = [2,3,1,1,4]: From index 0, you can jump up to 2 steps (reach index 1 or 2). From index 1, you can jump up to 3 steps (reach index 2, 3, or 4). You can reach the end! Return true. If you can't reach the end, return false.

### Approach
Track the farthest position you can reach. If you can't reach the current position, you can't reach the end. Steps: 1. This problem asks whether it's possible to jump from the first position to the last position in an array, where each value represents the maximum jump length from that position. 2. The greedy approach is to track the farthest position that can be reached from any position visited so far. 3. Steps of the algorithm: a. Initialize a variable maxReach to 0, representing the farthest position reachable. b. Iterate through each position in the array: If the current position i is beyond our maximum reach (i > maxReach), return false because we cannot reach this position. Update maxReach to be the maximum of the current maxReach and i + nums[i] (the furthest we can jump from the current position). If at any point maxReach is greater than or equal to the last index, return true because we can reach the end. 4. The key insight is that we don't need to try all possible jump combinations. We only need to know if we can reach each position and what the furthest position we can jump to from there. 5. As we iterate through the array, if we can reach a position i, we can also reach all positions between our previous position and i. 6. If at any point we find that we can't reach position i (because i > maxReach), we know we can't reach any position beyond i either, so we can immediately return false. 7. Time Complexity: O(n) where n is the length of the array. 8. Space Complexity: O(1) as we only use a single variable to track the maximum reachable position.

### Default Input
```
nums = [2, 3, 1, 1, 4]
```

### Code
```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    for (int i = 0; i < nums.length; i++) {
        if (i > maxReach) return false;
        maxReach = Math.max(maxReach, i + nums[i]);
        if (maxReach >= nums.length - 1) return true;
    }
    return true;
}
```

## Distribute Candies to Children

### Description
Distribute candies to children based on their ratings. Each child must get at least one candy. Children with higher ratings than neighbors must get more candies. It's like rewarding kids fairly based on performance. For example, given ratings [1,0,2], the optimal distribution would be [2,1,2] candies (total 5 candies): the first child gets 2 candies (more than the second child who has a lower rating), the second child gets 1 candy (minimum required), and the third child gets 2 candies (more than the second child who has a lower rating). Another example: for ratings [1,2,2], the distribution should be [1,2,2] candies (total 5 candies), where the second and third children get equal candies since they have equal ratings.

### Approach
Use two passes: left to right, then right to left. This ensures both neighbors are satisfied. Steps: 1. This problem requires distributing candies to children based on their ratings, with two rules: Each child must have at least one candy. Children with higher ratings than their neighbors must get more candies than their neighbors. 2. The greedy approach uses two passes through the array to ensure all constraints are satisfied. 3. Steps of the algorithm: a. Initialize an array of size n (number of children) with all values set to 1 (everyone gets at least one candy). b. First pass (left to right): Ensure that each child has more candies than the child to their left if they have a higher rating. For each child from index 1 to n-1: If ratings[i] > ratings[i-1], set candies[i] = candies[i-1] + 1. c. Second pass (right to left): Ensure that each child has more candies than the child to their right if they have a higher rating. For each child from index n-2 down to 0: If ratings[i] > ratings[i+1], set candies[i] = max(candies[i], candies[i+1] + 1). d. Sum up all the candies in the array to get the minimum total required. 4. The key insight is that we need two passes to handle both directions of the constraints (higher rated than left neighbor, higher rated than right neighbor). 5. The first pass ensures the relative ordering with respect to left neighbors is correct. 6. The second pass ensures the relative ordering with respect to right neighbors is correct, while preserving the constraints established in the first pass (that's why we take the maximum). 7. Time Complexity: O(n) where n is the number of children (length of the ratings array). 8. Space Complexity: O(n) for the candies array.

### Default Input
```
ratings = [1, 0, 2]
```

### Code
```java
public int candy(int[] ratings) {
    int n = ratings.length;
    int[] candies = new int[n];
    Arrays.fill(candies, 1);
    for (int i = 1; i < n; i++) {
        if (ratings[i] > ratings[i - 1]) {
            candies[i] = candies[i - 1] + 1;
        }
    }
    for (int i = n - 2; i >= 0; i--) {
        if (ratings[i] > ratings[i + 1]) {
            candies[i] = Math.max(candies[i], candies[i + 1] + 1);
        }
    }
    int sum = 0;
    for (int candy : candies) sum += candy;
    return sum;
}
```

## Valid Parentheses

### Description
Check if a string of parentheses, brackets, and braces is valid. All opening brackets must have matching closing brackets in the right order. It's like checking if nested containers are properly closed. For example, "()[]{}" is valid - each opening has a matching closing. "([)]" is invalid - the brackets are interleaved incorrectly. "({[]})" is valid - properly nested.

### Approach
Use a stack to track opening brackets. When you see a closing bracket, check if it matches the most recent opening. Steps: 1. This problem requires checking if a string containing various types of brackets is valid (all open brackets have corresponding closing brackets in the correct order). 2. The approach uses a stack data structure to track opening brackets and match them with closing brackets. 3. Steps of the algorithm: a. Initialize an empty stack. b. Iterate through each character in the input string: If the current character is an opening bracket ('(', '{', or '['), push it onto the stack. If the current character is a closing bracket (')', '}', or ']'): If the stack is empty, return false (no matching opening bracket). Pop the top element from the stack and check if it matches the current closing bracket: '(' should match with ')'. '{' should match with '}'. '[' should match with ']'. If there's a mismatch, return false. c. After processing all characters, check if the stack is empty: If empty, all brackets were properly matched, so return true. If not empty, there are unclosed opening brackets, so return false. 4. This approach effectively uses the Last-In-First-Out (LIFO) property of stacks to match the most recent opening bracket with the current closing bracket. 5. Time Complexity: O(n) where n is the length of the string. 6. Space Complexity: O(n) in the worst case, when all characters are opening brackets.

### Default Input
```
s = ()[]{}
```

### Code
```java
public boolean isValid(String s) {
    Stack<Character> stack = new Stack<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if ((c == ')' && top != '(') || 
                (c == '}' && top != '{') || 
                (c == ']' && top != '[')) {
                return false;
            }
        }
    }
    return stack.isEmpty();
}
```

## Generic Greedy Solve

### Description
A generic greedy algorithm example. This implementation sorts an array and computes a weighted sum. It demonstrates the common greedy pattern: sort first, then process. For example, with n=4 and arr=[1,2,3,4]: After sorting (already sorted), compute 1*1 + 2*2 + 3*3 + 4*4 = 1+4+9+16 = 30. This pattern appears in many greedy problems like job scheduling and resource allocation.

### Approach
Sort the array, then compute a weighted sum. This shows the typical greedy pattern. Steps: 1. This is a generic example of a greedy algorithm implementation. 2. For this specific implementation, the approach sorts the input array and computes a weighted sum of its elements. 3. Steps of the algorithm: a. Check if the array is empty (n = 0), if so, return 0. b. Sort the array in ascending order. c. Compute a weighted sum where each element arr[i] is multiplied by its position + 1 (i+1). 4. This is a common pattern in greedy algorithms: sort the input data according to some criteria and then process it in that order. 5. The specific weighting scheme used here (multiplying by position + 1) could represent various real-world problems, such as: Minimizing waiting times in job scheduling. Optimizing resource allocation based on priority. Computing weighted averages where more recent items have higher weights. 6. Time Complexity: O(n log n) where n is the length of the array, dominated by the sorting operation. 7. Space Complexity: O(1) additional space (excluding the input and output).

### Default Input
```
n = 4
arr = [1, 2, 3, 4]
```

### Code
```java
public int solve(int n, int[] arr) {
    if (n == 0) return 0;
    Arrays.sort(arr);
    int result = 0;
    for (int i = 0; i < n; i++) {
        result += arr[i] * (i + 1);
    }
    return result;
}
```

