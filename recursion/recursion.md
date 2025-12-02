| # | approach| code| defaultInput| description| endpoint| methodName| name| serviceFile|
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | At each element, decide to include or exclude it. Try both choices recursively. Steps: 1. Use recursion to explore all possible subsequences by making binary decisions at each element. 2. At each index, we have two choices: include the current element or exclude it. 3. Base cases: if target becomes 0, we found a valid subsequence; if we reach end without target=0, no valid subsequence. 4. If target becomes negative, prune this path as it's invalid. 5. Recursively call for both choices: solve(i+1, target-arr[i]) for inclusion and solve(i+1, target) for exclusion. 6. Return true if either recursive call returns true (OR operation). | public boolean checkSubsequenceSum(int[] nums, int target) {<br>    return solve(0, nums.length, nums, target);<br>}<br><br>private boolean solve(int i, int n, int[] arr, int k) {<br>    if (k == 0) return true;<br>    if (k < 0) return false;<br>    if (i == n) return k == 0;<br>    return solve(i + 1, n, arr, k - arr[i]) \|\| solve(i + 1, n, arr, k);<br>} | _complex_ | Check if any subsequence sums to the target. A subsequence is formed by picking some elements in order. It's like checking if you can pick items from a list to reach a total. For example, with array [1, 2, 3] and target 5, the answer is true because the subsequence [2, 3] sums to 5. With array [5, 2, 1] and target 10, the answer would be false since no subsequence sums to 10. | /api/recursion/check-subsequence-sum | checkSubsequenceSum | Check Subsequence Sum | RecursionService.java |
| 2 | Use backtracking. Include a number and reuse it, or skip it. Steps: 1. Use recursion with backtracking to explore combinations where numbers can be reused. 2. Start from the last candidate index and work backwards to handle order naturally. 3. For each position, we have two choices: exclude current candidate or include it. 4. If we include current candidate, we can use it again (stay at same index). 5. Base cases: if sum becomes 0, we found a valid combination; if sum < 0 or index < 0, backtrack. 6. Use a temporary list to build combinations and add copies to result when valid. | public List<List<Integer>> combinationSum(int[] candidates, int target) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    func(candidates, candidates.length - 1, target, new ArrayList<>(), ans);<br>    return ans;<br>}<br><br>private void func(int[] v, int i, int sum, List<Integer> v2, List<List<Integer>> ans) {<br>    if (sum == 0) {<br>        ans.add(new ArrayList<>(v2));<br>        return;<br>    }<br>    if (sum < 0 \|\| i < 0) {<br>        return;<br>    }<br>    func(v, i - 1, sum, v2, ans);<br>    v2.add(v[i]);<br>    func(v, i, sum - v[i], v2, ans);<br>    v2.remove(v2.size() - 1);<br>} | _complex_ | Find all ways to combine numbers to reach a target. You can use the same number multiple times. It's like making change with coins where you can use the same coin many times. For example, with candidates [2, 3, 6, 7] and target 7, the output would be [[2, 2, 3], [7]]. The combination [2, 2, 3] uses 2 twice (2+2+3=7) and the combination [7] uses 7 once (7=7). Two combinations are different if they contain different frequencies of at least one candidate. | /api/recursion/combination-sum | combinationSum | Combination Sum (Unlimited Repeats) | RecursionService.java |
| 3 | Sort first, then use backtracking. Skip duplicates at the same level. Steps: 1. Sort the array first to handle duplicates systematically. 2. Use recursion with backtracking, where each number can only be used once. 3. At each recursive level, iterate through remaining candidates starting from current index. 4. Skip duplicate values at the same recursion level using: if (j > i && v[j] == v[j-1]) continue. 5. This ensures we don't generate duplicate combinations while allowing duplicates within a single combination. 6. Include current candidate, recurse with next index, then backtrack by removing it. | public List<List<Integer>> combinationSum2(int[] candidates, int target) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    Arrays.sort(candidates);<br>    func2(candidates, 0, target, new ArrayList<>(), ans);<br>    return ans;<br>}<br><br>private void func2(int[] v, int i, int sum, List<Integer> v2, List<List<Integer>> ans) {<br>    if (sum == 0) {<br>        ans.add(new ArrayList<>(v2));<br>        return;<br>    }<br>    if (sum < 0 \|\| i >= v.length) {<br>        return;<br>    }<br>    for (int j = i; j < v.length; j++) {<br>        if (j > i && v[j] == v[j - 1]) {<br>            continue;<br>        }<br>        v2.add(v[j]);<br>        func2(v, j + 1, sum - v[j], v2, ans);<br>        v2.remove(v2.size() - 1);<br>    }<br>} | _complex_ | Find all unique combinations that sum to the target. Each number can only be used once. It's like picking items from a list to reach a total, but you can't reuse the same item. For example, with candidates [10, 1, 2, 7, 6, 1, 5] and target 8, the output would be [[1,1,6], [1,2,5], [1,7], [2,6]]. Note that [1,7] and [7,1] are considered the same combination. The array may contain duplicate values (like 1 appears twice), but each element can only be used once per combination. | /api/recursion/combination-sum-2 | combinationSum2 | Combination Sum II (No Repeats) | RecursionService.java |
| 4 | Build combinations recursively. Track sum and count. Steps: 1. Use recursion to build combinations of exactly k numbers from digits 1-9. 2. Maintain current sum, last used number, current combination list, and target k. 3. Base case: if sum equals target n AND we have exactly k numbers, add to result. 4. Early termination: if sum exceeds target or we have more than k numbers, return. 5. For each digit from last+1 to 9, include it if it doesn't exceed remaining sum. 6. Recursively build with updated sum, next starting digit, and incremented count. | public List<List<Integer>> combinationSum3(int k, int n) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    func3(n, 1, new ArrayList<>(), k, ans);<br>    return ans;<br>}<br><br>private void func3(int sum, int last, List<Integer> nums, int k, List<List<Integer>> ans) {<br>    if (sum == 0 && nums.size() == k) {<br>        ans.add(new ArrayList<>(nums));<br>        return;<br>    }<br>    if (sum <= 0 \|\| nums.size() > k) return;<br><br>    for (int i = last; i <= 9; i++) {<br>        if (i <= sum) {<br>            nums.add(i);<br>            func3(sum - i, i + 1, nums, k, ans);<br>            nums.remove(nums.size() - 1);<br>        } else {<br>            break;<br>        }<br>    }<br>} | _complex_ | Find all ways to pick exactly k numbers from 1 to 9 that sum to n. Each number can only be used once. It's like picking k cards that add up to a target value. For example, when k=3 and n=7, the output should be [[1,2,4], [1,3,3], [2,2,3]]. This is because 1+2+4=7, 1+3+3=7, and 2+2+3=7, and each combination uses exactly 3 numbers that sum to 7. For k=3 and n=9, the output would include combinations like [1,2,6], [1,3,5], [2,3,4], etc., where each contains exactly 3 numbers summing to 9. | /api/recursion/combination-sum-3 | combinationSum3 | Combination Sum III (K Numbers, 1-9) | RecursionService.java |
| 5 | Count by including or excluding each element. Add up all valid paths. Steps: 1. Use recursion with inclusion/exclusion pattern to count valid subsequences. 2. At each index, we have two choices: include current element or exclude it. 3. Base case: if we reach end of array, return 1 if sum is 0 (found valid subsequence), else 0. 4. If we include current element, subtract it from target sum and recurse. 5. If we exclude current element, keep sum same and recurse. 6. Return sum of both recursive calls to count all possible valid subsequences. | public int countSubsequenceWithTargetSum(int[] nums, int target) {<br>    return func4(0, target, nums);<br>}<br><br>private int func4(int ind, int sum, int[] nums) {<br>    if (ind == nums.length) {<br>        if (sum == 0) return 1;<br>        else return 0;<br>    }<br>    return func4(ind + 1, sum - nums[ind], nums) + func4(ind + 1, sum, nums);<br>} | _complex_ | Count how many subsequences sum to the target. A subsequence picks elements in order. It's like counting all ways to pick items that add up to a total. For example, with array [1, 2, 3] and target 3, there are 2 subsequences with sum 3: [1, 2] and [3]. With array [1, 1, 1, 1] and target 2, there would be 6 subsequences: four ways to choose two 1's ([1,1] at different positions) and one way to choose [1,1] from the first two positions and one way from the last two positions. | /api/recursion/count-subsequence-with-target-sum | countSubsequenceWithTargetSum | Count Subsequences with Target Sum | RecursionService.java |
| 6 | Start from each cell. Use DFS to explore all directions. Mark visited cells temporarily. Steps: 1. Try starting the word search from every cell in the board. 2. Use DFS recursion to explore all 4 directions (up, down, left, right) from current cell. 3. Mark current cell as visited by temporarily changing its value to avoid revisiting. 4. Base cases: if we've matched entire word return true; if out of bounds or character mismatch return false. 5. Recursively search in all 4 directions with next character index. 6. Restore original cell value after recursive calls (backtracking) to allow other paths to use it. | public boolean exist(char[][] board, String word) {<br>    for (int i = 0; i < board.length; i++) {<br>        for (int j = 0; j < board[0].length; j++) {<br>            if (board[i][j] == word.charAt(0)) {<br>                if (func5(board, i, j, word, 0)) {<br>                    return true;<br>                }<br>            }<br>        }<br>    }<br>    return false;<br>}<br><br>private boolean func5(char[][] board, int i, int j, String word, int k) {<br>    if (k == word.length()) {<br>        return true;<br>    }<br>    if (i < 0 \|\| j < 0 \|\| i >= board.length \|\| j >= board[0].length \|\| word.charAt(k) != board[i][j]) {<br>        return false;<br>    }<br><br>    char temp = board[i][j];<br>    board[i][j] = ' ';<br><br>    boolean ans = func5(board, i + 1, j, word, k + 1) \|\|<br>                  func5(board, i - 1, j, word, k + 1) \|\|<br>                  func5(board, i, j + 1, word, k + 1) \|\|<br>                  func5(board, i, j - 1, word, k + 1);<br><br>    board[i][j] = temp;<br>    return ans;<br>} | _complex_ | Check if a word can be found in a 2D grid by moving to adjacent cells. It's like a word search puzzle. For example, in the board [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']] and word 'ABCCED', the answer is true because we can trace the word by moving from 'A' → 'B' → 'C' → 'C' → 'E' → 'D'. For the same board and word 'SEE', the answer would also be true, but for 'ABCB', it would be false because we can't reuse the 'B' cell that was already used in the path. | /api/recursion/exist | exist | Word Search in 2D Board | RecursionService.java |
| 7 | Start from top-left. Try all four directions recursively. Mark visited cells. Steps: 1. Start from top-left corner (0,0) and try to reach bottom-right corner (n-1,n-1). 2. Use recursion with backtracking to explore all 4 directions: Down(D), Right(R), Up(U), Left(L). 3. Mark current cell as visited (set to 0) to prevent revisiting in current path. 4. Base case: if we reach destination (n-1,n-1), add current path string to result. 5. Try each direction if it's within bounds and cell is not blocked (value = 1). 6. After exploring each direction, restore cell value (set back to 1) for other paths to use. | public List<String> findPath(int[][] grid) {<br>    int n = grid.length;<br>    List<String> result = new ArrayList<>();<br>    if (grid[0][0] == 0 \|\| grid[n - 1][n - 1] == 0) {<br>        return result;<br>    }<br>    path(grid, 0, 0, "", n, result);<br>    Collections.sort(result);<br>    return result;<br>}<br><br>private void path(int[][] m, int x, int y, String dir, int n, List<String> result) {<br>    if (x == n - 1 && y == n - 1) {<br>        result.add(dir);<br>        return;<br>    }<br>    if (m[x][y] == 0) return;<br>    <br>    m[x][y] = 0;<br>    <br>    if (x < n - 1) path(m, x + 1, y, dir + 'D', n, result);<br>    if (y < n - 1) path(m, x, y + 1, dir + 'R', n, result);<br>    if (x > 0) path(m, x - 1, y, dir + 'U', n, result);<br>    if (y > 0) path(m, x, y - 1, dir + 'L', n, result);<br>    <br>    m[x][y] = 1;<br>} | _complex_ | Find all paths for a rat to escape a maze. The rat starts at top-left and must reach bottom-right. It's like finding all routes through a maze. For example, in a 4×4 grid [[1,0,0,0],[1,1,0,1],[0,1,0,0],[1,1,1,1]], one possible path is 'DDRR' (Down, Down, Right, Right). The output should be a list of all possible path strings in lexicographical order (alphabetical order). | /api/recursion/find-path | findPath | Rat in a Maze (Find All Paths) | RecursionService.java |
| 8 | Track open and close counts. Add '(' or ')' while maintaining balance. Steps: 1. Use recursion to build valid parentheses strings by tracking open and close counts. 2. Base case: when both open and close counts equal n, we have a complete valid string. 3. We can add '(' if current open count is less than n (haven't used all opening brackets). 4. We can add ')' if current close count is less than open count (maintain validity). 5. Build string character by character, ensuring we never have more ')' than '(' at any point. 6. This ensures all generated strings are well-formed parentheses combinations. | public List<String> generateParenthesis(int n) {<br>    List<String> result = new ArrayList<>();<br>    generate(0, 0, n, "", result);<br>    return result;<br>}<br><br>private void generate(int open, int close, int n, String current, List<String> result) {<br>    if (open == close && open + close == 2 * n) {<br>        result.add(current);<br>        return;<br>    }<br>    if (open < n) {<br>        generate(open + 1, close, n, current + '(', result);<br>    }<br>    if (close < open) {<br>        generate(open, close + 1, n, current + ')', result);<br>    }<br>} | _complex_ | Generate all valid parentheses combinations with n pairs. Valid means every closing bracket has a matching opening bracket before it. It's like creating balanced expressions. For example, when n=3, the output should include: ['((()))', '(()())', '(())()', '()(())', '()()()'], representing all 5 possible valid combinations. When n=2, the output would be ['(())', '()()'], and for n=1, just ['()']. | /api/recursion/generate-parenthesis | generateParenthesis | Generate Parentheses | RecursionService.java |
| 9 | Try assigning colors to each node. Check if it's safe before proceeding. Steps: 1. Convert edge list to adjacency list representation for efficient neighbor lookup. 2. Use recursion with backtracking to try assigning each of m colors to each node. 3. For each node, try colors 1 to m and check if assignment is safe. 4. A color is safe if no adjacent node already has that color. 5. If current assignment is safe, recursively color the next node. 6. If we successfully color all n nodes, return true; otherwise backtrack and try next color. | public boolean graphColoring(int[][] edges, int m, int n) {<br>    List<List<Integer>> adj = new ArrayList<>();<br>    for (int i = 0; i < n; i++) {<br>        adj.add(new ArrayList<>());<br>    }<br>    for (int[] edge : edges) {<br>        adj.get(edge[0]).add(edge[1]);<br>        adj.get(edge[1]).add(edge[0]);<br>    }<br>    int[] colors = new int[n];<br>    return solve6(0, m, n, colors, adj);<br>}<br><br>private boolean solve6(int node, int m, int n, int[] colors, List<List<Integer>> adj) {<br>    if (n == node) return true;<br>    for (int i = 1; i <= m; i++) {<br>        if (isSafe(i, node, colors, adj)) {<br>            colors[node] = i;<br>            if (solve6(node + 1, m, n, colors, adj)) return true;<br>            colors[node] = 0;<br>        }<br>    }<br>    return false;<br>}<br><br>private boolean isSafe(int col, int node, int[] colors, List<List<Integer>> adj) {<br>    for (int neighbor : adj.get(node)) {<br>        if (colors[neighbor] == col) return false;<br>    }<br>    return true;<br>} | _complex_ | Check if a graph can be colored with m colors so no adjacent nodes share a color. It's like coloring a map where neighboring regions must be different. For example, with a graph having edges [[0,1],[1,2],[2,0]] (a triangle), m=3, and n=3 nodes, the answer is true because we can color node 0 with color 1, node 1 with color 2, and node 2 with color 3. If m=2 for the same graph, the answer would be false because a triangle requires at least 3 colors to ensure no adjacent nodes have the same color. Return true if the graph can be colored with at most m colors, otherwise false. | /api/recursion/graph-coloring | graphColoring | Graph Coloring Problem | RecursionService.java |
| 10 | Try all ways to split the string. Check if each part is a palindrome. Steps: 1. Use recursion with backtracking to try all possible ways to partition the string. 2. At each position, try extending the current substring one character at a time. 3. For each potential substring, check if it's a palindrome using two-pointer technique. 4. If current substring is palindrome, add it to current path and recurse on remaining string. 5. Base case: when we reach end of string, add current path to result. 6. Backtrack by removing last added substring to explore other partitioning possibilities. | public List<List<String>> partition(String s) {<br>    List<List<String>> res = new ArrayList<>();<br>    List<String> path = new ArrayList<>();<br>    dfs(0, s, path, res);<br>    return res;<br>}<br><br>private void dfs(int index, String s, List<String> path, List<List<String>> res) {<br>    if (index == s.length()) {<br>        res.add(new ArrayList<>(path));<br>        return;<br>    }<br>    for (int i = index; i < s.length(); i++) {<br>        if (isPalindrome(s, index, i)) {<br>            path.add(s.substring(index, i + 1));<br>            dfs(i + 1, s, path, res);<br>            path.remove(path.size() - 1);<br>        }<br>    }<br>}<br><br>private boolean isPalindrome(String s, int start, int end) {<br>    while (start <= end) {<br>        if (s.charAt(start++) != s.charAt(end--))<br>            return false;<br>    }<br>    return true;<br>} | _complex_ | Split a string into palindromes. Every part must read the same forward and backward. It's like breaking a word into palindrome pieces. For example, with input string 'aab', the output would be [['a','a','b'], ['aa','b']]. This is because both partitions are valid: ['a','a','b'] (three individual characters, where 'a' and 'a' are palindromes of length 1, and 'b' is a single character) and ['aa','b'] ('aa' is a palindrome of length 2, and 'b' is a single character). For string 'aba', the output would include [['a','b','a'], ['aba']] as 'aba' is itself a palindrome. | /api/recursion/partition | partition | Palindrome Partitioning | RecursionService.java |
| 11 | Map digits to letters. Build combinations recursively. Steps: 1. Create a mapping from digits (2-9) to their corresponding letters on phone keypad. 2. Use recursion to build all possible letter combinations for the input digits. 3. For each digit, iterate through all its possible letters. 4. Base case: when we've processed all digits, add current combination to result. 5. For each letter of current digit, recursively build combinations with remaining digits. 6. Build string incrementally by appending each chosen letter to current combination. | public List<String> letterCombinations(String digits) {<br>    List<String> ans = new ArrayList<>();<br>    if (digits.length() == 0) return ans;<br>    helper(digits, ans, 0, "");<br>    return ans;<br>}<br><br>private void helper(String digits, List<String> ans, int index, String current) {<br>    if (index == digits.length()) {<br>        ans.add(current);<br>        return;<br>    }<br>    String s = map[digits.charAt(index) - '0'];<br>    for (int i = 0; i < s.length(); i++) {<br>        helper(digits, ans, index + 1, current + s.charAt(i));<br>    }<br>}<br><br>private final String[] map = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"}; | _complex_ | Convert phone digits to all possible letter combinations. Each digit maps to letters on a phone keypad. It's like typing on an old phone where each number has multiple letters. For example, with input '23', the output would be ['ad','ae','af','bd','be','bf','cd','ce','cf']. This is because digit 2 can be 'a', 'b', or 'c', and digit 3 can be 'd', 'e', or 'f', so all possible combinations are listed. With input '2', the output would simply be ['a','b','c']. | /api/recursion/letter-combinations | letterCombinations | Letter Combinations of a Phone Number | RecursionService.java |
| 12 | Use fast exponentiation. For even powers, square the base and halve the exponent. Steps: 1. Use fast exponentiation algorithm with recursion for O(log n) time complexity. 2. Handle negative exponents by taking reciprocal of positive power result. 3. Base cases: x^0 = 1, x^1 = x. 4. For even exponents: x^n = (x^2)^(n/2) - square the base and halve the exponent. 5. For odd exponents: x^n = x * x^(n-1) - multiply by x and recurse with n-1. 6. This divides the problem size by 2 in most cases, leading to logarithmic time complexity. | public double myPow(double x, int n) {<br>    if (n < 0) {<br>        return 1.0 / power(x, -1L * n);<br>    }<br>    return power(x, n);<br>}<br><br>private double power(double x, long n) {<br>    if (n == 0) return 1.0;<br>    if (n == 1) return x;<br>    if (n % 2 == 0) {<br>        return power(x * x, n / 2);<br>    }<br>    return x * power(x, n - 1);<br>} | _complex_ | Calculate x to the power n efficiently. Use a smart method that cuts the work in half each time. It's like multiplying faster by grouping. For example, calculating 2.0^10 would yield 1024.0 (2^10 = 2×2×2×2×2×2×2×2×2×2 = 1024), while 2.0^(-2) would give 0.25 (2^(-2) = 1/2^2 = 1/4 = 0.25). The implementation should achieve logarithmic time complexity using a divide and conquer approach rather than computing multiplication n times linearly. | /api/recursion/my-pow | myPow | Power Function (x^n) | RecursionService.java |
| 13 | For each element, decide to include or exclude it. Try both choices. Steps: 1. Use recursion with backtracking to generate all 2^n possible subsets. 2. At each element, we have two choices: include it in current subset or exclude it. 3. Base case: when we reach end of array, add current subset to result. 4. First recurse excluding current element, then include it and recurse again. 5. Use backtracking to remove element after including it to explore other possibilities. 6. This systematically explores all combinations of including/excluding each element. | public List<List<Integer>> powerSet(int[] nums) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    List<Integer> current = new ArrayList<>();<br>    backtrack(0, nums.length, nums, current, ans);<br>    return ans;<br>}<br><br>private void backtrack(int index, int n, int[] nums, List<Integer> current, List<List<Integer>> ans) {<br>    if (index == n) {<br>        ans.add(new ArrayList<>(current));<br>        return;<br>    }<br>    backtrack(index + 1, n, nums, current, ans);<br>    current.add(nums[index]);<br>    backtrack(index + 1, n, nums, current, ans);<br>    current.remove(current.size() - 1);<br>} | _complex_ | Find all possible subsets of an array. A subset is any combination of elements, including the empty set. It's like listing all ways to pick items from a collection. For example, with input [1,2,3], the output would be [[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]. This includes the empty set [], all individual elements [1], [2], [3], all pairs [1,2], [1,3], [2,3], and the full set [1,2,3]. For n elements, there will be 2^n total subsets. | /api/recursion/power-set | powerSet | Power Set (All Subsets) | RecursionService.java |
| 14 | Place queens row by row. Check if each position is safe. Steps: 1. Use recursion with backtracking to place queens row by row on the chessboard. 2. For each row, try placing a queen in each column and check if position is safe. 3. A position is safe if no other queen can attack it (no conflicts in column, diagonal, anti-diagonal). 4. Base case: if we've successfully placed queens in all n rows, add board configuration to result. 5. After placing a queen, recursively try to place remaining queens in subsequent rows. 6. If placement fails, backtrack by removing queen and trying next column position. | public List<List<String>> solveNQueens(int n) {<br>    List<List<String>> result = new ArrayList<>();<br>    char[][] board = new char[n][n];<br>    for (int i = 0; i < n; i++) {<br>        Arrays.fill(board[i], '.');<br>    }<br>    solveNQueensHelper(0, board, result);<br>    return result;<br>}<br><br>private void solveNQueensHelper(int row, char[][] board, List<List<String>> result) {<br>    if (row == board.length) {<br>        List<String> solution = new ArrayList<>();<br>        for (char[] rowArray : board) {<br>            solution.add(new String(rowArray));<br>        }<br>        result.add(solution);<br>        return;<br>    }<br>    <br>    for (int col = 0; col < board.length; col++) {<br>        if (isNQueensSafe(board, row, col)) {<br>            board[row][col] = 'Q';<br>            solveNQueensHelper(row + 1, board, result);<br>            board[row][col] = '.';<br>        }<br>    }<br>}<br><br>private boolean isNQueensSafe(char[][] board, int row, int col) {<br>    for (int i = 0; i < row; i++) {<br>        if (board[i][col] == 'Q') return false;<br>    }<br>    <br>    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {<br>        if (board[i][j] == 'Q') return false;<br>    }<br>    <br>    for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {<br>        if (board[i][j] == 'Q') return false;<br>    }<br>    <br>    return true;<br>} | _complex_ | Place n queens on an n×n chessboard so none attack each other. Queens attack horizontally, vertically, and diagonally. It's like solving a puzzle where queens must stay safe. For example, for n=4, one possible solution is [['.Q..', '...Q', 'Q...', '..Q.']], visualized as: .Q.. ...Q Q... ..Q. For n=4, there are 2 distinct solutions total. | /api/recursion/solve-n-queens | solveNQueens | N-Queens Problem | RecursionService.java |
| 15 | Find empty cells. Try digits 1-9. Check if valid. Steps: 1. Use recursion with backtracking to fill empty cells one by one. 2. Scan board from top-left to find first empty cell (marked with '.'). 3. For each empty cell, try placing digits 1-9 and check if placement is valid. 4. A placement is valid if digit doesn't appear in same row, column, or 3x3 sub-box. 5. If placement is valid, place digit and recursively solve remaining puzzle. 6. If recursive call succeeds, puzzle is solved; otherwise backtrack by removing digit and try next. | public char[][] solveSudoku(char[][] board) {<br>    solve(board);<br>    return board;<br>}<br><br>private boolean solve(char[][] board) {<br>    for (int i = 0; i < 9; i++) {<br>        for (int j = 0; j < 9; j++) {<br>            if (board[i][j] == '.') {<br>                for (char c = '1'; c <= '9'; c++) {<br>                    if (isSudokuSafe(board, i, j, c)) {<br>                        board[i][j] = c;<br>                        if (solve(board))<br>                            return true;<br>                        else<br>                            board[i][j] = '.';<br>                    }<br>                }<br>                return false;<br>            }<br>        }<br>    }<br>    return true;<br>}<br><br>private boolean isSudokuSafe(char[][] board, int row, int col, char c) {<br>    for (int i = 0; i < 9; i++) {<br>        if (board[i][col] == c)<br>            return false;<br>        if (board[row][i] == c)<br>            return false;<br>        if (board[3 * (row / 3) + i / 3][3 * (col / 3) + i % 3] == c)<br>            return false;<br>    }<br>    return true;<br>} | _complex_ | Solve a Sudoku puzzle by filling empty cells. Each row, column, and 3×3 box must have digits 1-9 exactly once. It's like solving a number puzzle with strict rules. For example, given a board with some initial values like '5' in the top-left cell and '3' next to it, your solution should find a valid filling for all empty cells that satisfies all Sudoku constraints. | /api/recursion/solve-sudoku | solveSudoku | Sudoku Solver | RecursionService.java |
| 16 | Sort first. Skip duplicates at the same level. Steps: 1. Sort the input array first to handle duplicates systematically. 2. Use recursion with backtracking, similar to generating power set but with duplicate handling. 3. Add current subset to result at beginning of each recursive call (including empty subset). 4. For each remaining element, decide whether to include it in current subset. 5. Skip duplicate elements at same recursion level using: if (i > index && nums[i] == nums[i-1]) continue. 6. This ensures we generate each unique subset exactly once even with duplicate input elements. | public List<List<Integer>> subsetsWithDup(int[] nums) {<br>    List<List<Integer>> result = new ArrayList<>();<br>    Arrays.sort(nums);<br>    subsetsWithDupHelper(0, nums, new ArrayList<>(), result);<br>    return result;<br>}<br><br>private void subsetsWithDupHelper(int index, int[] nums, List<Integer> current, List<List<Integer>> result) {<br>    result.add(new ArrayList<>(current));<br>    <br>    for (int i = index; i < nums.length; i++) {<br>        if (i > index && nums[i] == nums[i - 1]) continue;<br>        current.add(nums[i]);<br>        subsetsWithDupHelper(i + 1, nums, current, result);<br>        current.remove(current.size() - 1);<br>    }<br>} | _complex_ | Find all unique subsets when the array has duplicates. Skip duplicate subsets. It's like listing all ways to pick items, but don't repeat identical combinations. For example, with input [1,2,2], the output would be [[], [1], [2], [1,2], [2,2], [1,2,2]]. Note that [2] appears only once in the output even though there are two 2's in the input, and [1,2] represents including the first 2. In contrast, [2,2] means including both 2's. With input [1,2,2,3], possible subsets would include [], [1], [2], [3], [1,2], [1,3], [2,3], [2,2], [1,2,2], [2,2,3], [1,2,3], [1,2,2,3]. | /api/recursion/subsets-with-dup | subsetsWithDup | Subsets With Duplicates | RecursionService.java |
| 17 | Include or exclude each element. Track the sum. Steps: 1. Use recursion to generate all possible subsets and collect their sums. 2. At each element, we have two choices: include it in current sum or exclude it. 3. Base case: when we reach end of array, add current accumulated sum to result list. 4. First recurse including current element (add to sum), then recurse excluding it (keep sum same). 5. This generates all 2^n possible subset sums including empty subset (sum = 0). 6. The recursive tree explores all combinations of including/excluding each element. | public List<Integer> subsetSums(int[] nums) {<br>    List<Integer> ans = new ArrayList<>();<br>    func(0, 0, nums, ans);<br>    return ans;<br>}<br><br>private void func(int ind, int sum, int[] nums, List<Integer> ans) {<br>    if (ind == nums.length) {<br>        ans.add(sum);<br>        return;<br>    }<br>    func(ind + 1, sum + nums[ind], nums, ans);<br>    func(ind + 1, sum, nums, ans);<br>} | _complex_ | Find all possible sums you can make from subsets of the array. It's like listing all totals you can get by picking different combinations. For example, with input [1,2,3], the output would be [0,1,2,3,3,4,5,6]. This is because: empty subset [] sums to 0, subset [1] sums to 1, subset [2] sums to 2, subset [3] sums to 3, subset [1,2] sums to 3, subset [1,3] sums to 4, subset [2,3] sums to 5, and subset [1,2,3] sums to 6. For n elements, there will be 2^n different subset sums (though some values may be repeated). | /api/recursion/subset-sums | subsetSums | Subset Sums | RecursionService.java |

### Item 1
| Property | Value |
| --- | --- |
| approach | At each element, decide to include or exclude it. Try both choices recursively. Steps: 1. Use recursion to explore all possible subsequences by making binary decisions at each element. 2. At each index, we have two choices: include the current element or exclude it. 3. Base cases: if target becomes 0, we found a valid subsequence; if we reach end without target=0, no valid subsequence. 4. If target becomes negative, prune this path as it's invalid. 5. Recursively call for both choices: solve(i+1, target-arr[i]) for inclusion and solve(i+1, target) for exclusion. 6. Return true if either recursive call returns true (OR operation). |
| code | public boolean checkSubsequenceSum(int[] nums, int target) {<br>    return solve(0, nums.length, nums, target);<br>}<br><br>private boolean solve(int i, int n, int[] arr, int k) {<br>    if (k == 0) return true;<br>    if (k < 0) return false;<br>    if (i == n) return k == 0;<br>    return solve(i + 1, n, arr, k - arr[i]) \|\| solve(i + 1, n, arr, k);<br>} |
| defaultInput | _object_ |
| description | Check if any subsequence sums to the target. A subsequence is formed by picking some elements in order. It's like checking if you can pick items from a list to reach a total. For example, with array [1, 2, 3] and target 5, the answer is true because the subsequence [2, 3] sums to 5. With array [5, 2, 1] and target 10, the answer would be false since no subsequence sums to 10. |
| endpoint | /api/recursion/check-subsequence-sum |
| methodName | checkSubsequenceSum |
| name | Check Subsequence Sum |
| serviceFile | RecursionService.java |

#### Item 1.defaultInput
| Property | Value |
| --- | --- |
| nums | [1, 2, 3] |
| target | 5 |

### Item 2
| Property | Value |
| --- | --- |
| approach | Use backtracking. Include a number and reuse it, or skip it. Steps: 1. Use recursion with backtracking to explore combinations where numbers can be reused. 2. Start from the last candidate index and work backwards to handle order naturally. 3. For each position, we have two choices: exclude current candidate or include it. 4. If we include current candidate, we can use it again (stay at same index). 5. Base cases: if sum becomes 0, we found a valid combination; if sum < 0 or index < 0, backtrack. 6. Use a temporary list to build combinations and add copies to result when valid. |
| code | public List<List<Integer>> combinationSum(int[] candidates, int target) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    func(candidates, candidates.length - 1, target, new ArrayList<>(), ans);<br>    return ans;<br>}<br><br>private void func(int[] v, int i, int sum, List<Integer> v2, List<List<Integer>> ans) {<br>    if (sum == 0) {<br>        ans.add(new ArrayList<>(v2));<br>        return;<br>    }<br>    if (sum < 0 \|\| i < 0) {<br>        return;<br>    }<br>    func(v, i - 1, sum, v2, ans);<br>    v2.add(v[i]);<br>    func(v, i, sum - v[i], v2, ans);<br>    v2.remove(v2.size() - 1);<br>} |
| defaultInput | _object_ |
| description | Find all ways to combine numbers to reach a target. You can use the same number multiple times. It's like making change with coins where you can use the same coin many times. For example, with candidates [2, 3, 6, 7] and target 7, the output would be [[2, 2, 3], [7]]. The combination [2, 2, 3] uses 2 twice (2+2+3=7) and the combination [7] uses 7 once (7=7). Two combinations are different if they contain different frequencies of at least one candidate. |
| endpoint | /api/recursion/combination-sum |
| methodName | combinationSum |
| name | Combination Sum (Unlimited Repeats) |
| serviceFile | RecursionService.java |

#### Item 2.defaultInput
| Property | Value |
| --- | --- |
| candidates | [2, 3, 6, 7] |
| target | 7 |

### Item 3
| Property | Value |
| --- | --- |
| approach | Sort first, then use backtracking. Skip duplicates at the same level. Steps: 1. Sort the array first to handle duplicates systematically. 2. Use recursion with backtracking, where each number can only be used once. 3. At each recursive level, iterate through remaining candidates starting from current index. 4. Skip duplicate values at the same recursion level using: if (j > i && v[j] == v[j-1]) continue. 5. This ensures we don't generate duplicate combinations while allowing duplicates within a single combination. 6. Include current candidate, recurse with next index, then backtrack by removing it. |
| code | public List<List<Integer>> combinationSum2(int[] candidates, int target) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    Arrays.sort(candidates);<br>    func2(candidates, 0, target, new ArrayList<>(), ans);<br>    return ans;<br>}<br><br>private void func2(int[] v, int i, int sum, List<Integer> v2, List<List<Integer>> ans) {<br>    if (sum == 0) {<br>        ans.add(new ArrayList<>(v2));<br>        return;<br>    }<br>    if (sum < 0 \|\| i >= v.length) {<br>        return;<br>    }<br>    for (int j = i; j < v.length; j++) {<br>        if (j > i && v[j] == v[j - 1]) {<br>            continue;<br>        }<br>        v2.add(v[j]);<br>        func2(v, j + 1, sum - v[j], v2, ans);<br>        v2.remove(v2.size() - 1);<br>    }<br>} |
| defaultInput | _object_ |
| description | Find all unique combinations that sum to the target. Each number can only be used once. It's like picking items from a list to reach a total, but you can't reuse the same item. For example, with candidates [10, 1, 2, 7, 6, 1, 5] and target 8, the output would be [[1,1,6], [1,2,5], [1,7], [2,6]]. Note that [1,7] and [7,1] are considered the same combination. The array may contain duplicate values (like 1 appears twice), but each element can only be used once per combination. |
| endpoint | /api/recursion/combination-sum-2 |
| methodName | combinationSum2 |
| name | Combination Sum II (No Repeats) |
| serviceFile | RecursionService.java |

#### Item 3.defaultInput
| Property | Value |
| --- | --- |
| candidates | [10, 1, 2, 7, 6, 1, 5] |
| target | 8 |

### Item 4
| Property | Value |
| --- | --- |
| approach | Build combinations recursively. Track sum and count. Steps: 1. Use recursion to build combinations of exactly k numbers from digits 1-9. 2. Maintain current sum, last used number, current combination list, and target k. 3. Base case: if sum equals target n AND we have exactly k numbers, add to result. 4. Early termination: if sum exceeds target or we have more than k numbers, return. 5. For each digit from last+1 to 9, include it if it doesn't exceed remaining sum. 6. Recursively build with updated sum, next starting digit, and incremented count. |
| code | public List<List<Integer>> combinationSum3(int k, int n) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    func3(n, 1, new ArrayList<>(), k, ans);<br>    return ans;<br>}<br><br>private void func3(int sum, int last, List<Integer> nums, int k, List<List<Integer>> ans) {<br>    if (sum == 0 && nums.size() == k) {<br>        ans.add(new ArrayList<>(nums));<br>        return;<br>    }<br>    if (sum <= 0 \|\| nums.size() > k) return;<br><br>    for (int i = last; i <= 9; i++) {<br>        if (i <= sum) {<br>            nums.add(i);<br>            func3(sum - i, i + 1, nums, k, ans);<br>            nums.remove(nums.size() - 1);<br>        } else {<br>            break;<br>        }<br>    }<br>} |
| defaultInput | _object_ |
| description | Find all ways to pick exactly k numbers from 1 to 9 that sum to n. Each number can only be used once. It's like picking k cards that add up to a target value. For example, when k=3 and n=7, the output should be [[1,2,4], [1,3,3], [2,2,3]]. This is because 1+2+4=7, 1+3+3=7, and 2+2+3=7, and each combination uses exactly 3 numbers that sum to 7. For k=3 and n=9, the output would include combinations like [1,2,6], [1,3,5], [2,3,4], etc., where each contains exactly 3 numbers summing to 9. |
| endpoint | /api/recursion/combination-sum-3 |
| methodName | combinationSum3 |
| name | Combination Sum III (K Numbers, 1-9) |
| serviceFile | RecursionService.java |

#### Item 4.defaultInput
| Property | Value |
| --- | --- |
| k | 3 |
| n | 7 |

### Item 5
| Property | Value |
| --- | --- |
| approach | Count by including or excluding each element. Add up all valid paths. Steps: 1. Use recursion with inclusion/exclusion pattern to count valid subsequences. 2. At each index, we have two choices: include current element or exclude it. 3. Base case: if we reach end of array, return 1 if sum is 0 (found valid subsequence), else 0. 4. If we include current element, subtract it from target sum and recurse. 5. If we exclude current element, keep sum same and recurse. 6. Return sum of both recursive calls to count all possible valid subsequences. |
| code | public int countSubsequenceWithTargetSum(int[] nums, int target) {<br>    return func4(0, target, nums);<br>}<br><br>private int func4(int ind, int sum, int[] nums) {<br>    if (ind == nums.length) {<br>        if (sum == 0) return 1;<br>        else return 0;<br>    }<br>    return func4(ind + 1, sum - nums[ind], nums) + func4(ind + 1, sum, nums);<br>} |
| defaultInput | _object_ |
| description | Count how many subsequences sum to the target. A subsequence picks elements in order. It's like counting all ways to pick items that add up to a total. For example, with array [1, 2, 3] and target 3, there are 2 subsequences with sum 3: [1, 2] and [3]. With array [1, 1, 1, 1] and target 2, there would be 6 subsequences: four ways to choose two 1's ([1,1] at different positions) and one way to choose [1,1] from the first two positions and one way from the last two positions. |
| endpoint | /api/recursion/count-subsequence-with-target-sum |
| methodName | countSubsequenceWithTargetSum |
| name | Count Subsequences with Target Sum |
| serviceFile | RecursionService.java |

#### Item 5.defaultInput
| Property | Value |
| --- | --- |
| nums | [1, 2, 3] |
| target | 3 |

### Item 6
| Property | Value |
| --- | --- |
| approach | Start from each cell. Use DFS to explore all directions. Mark visited cells temporarily. Steps: 1. Try starting the word search from every cell in the board. 2. Use DFS recursion to explore all 4 directions (up, down, left, right) from current cell. 3. Mark current cell as visited by temporarily changing its value to avoid revisiting. 4. Base cases: if we've matched entire word return true; if out of bounds or character mismatch return false. 5. Recursively search in all 4 directions with next character index. 6. Restore original cell value after recursive calls (backtracking) to allow other paths to use it. |
| code | public boolean exist(char[][] board, String word) {<br>    for (int i = 0; i < board.length; i++) {<br>        for (int j = 0; j < board[0].length; j++) {<br>            if (board[i][j] == word.charAt(0)) {<br>                if (func5(board, i, j, word, 0)) {<br>                    return true;<br>                }<br>            }<br>        }<br>    }<br>    return false;<br>}<br><br>private boolean func5(char[][] board, int i, int j, String word, int k) {<br>    if (k == word.length()) {<br>        return true;<br>    }<br>    if (i < 0 \|\| j < 0 \|\| i >= board.length \|\| j >= board[0].length \|\| word.charAt(k) != board[i][j]) {<br>        return false;<br>    }<br><br>    char temp = board[i][j];<br>    board[i][j] = ' ';<br><br>    boolean ans = func5(board, i + 1, j, word, k + 1) \|\|<br>                  func5(board, i - 1, j, word, k + 1) \|\|<br>                  func5(board, i, j + 1, word, k + 1) \|\|<br>                  func5(board, i, j - 1, word, k + 1);<br><br>    board[i][j] = temp;<br>    return ans;<br>} |
| defaultInput | _object_ |
| description | Check if a word can be found in a 2D grid by moving to adjacent cells. It's like a word search puzzle. For example, in the board [['A','B','C','E'],['S','F','C','S'],['A','D','E','E']] and word 'ABCCED', the answer is true because we can trace the word by moving from 'A' → 'B' → 'C' → 'C' → 'E' → 'D'. For the same board and word 'SEE', the answer would also be true, but for 'ABCB', it would be false because we can't reuse the 'B' cell that was already used in the path. |
| endpoint | /api/recursion/exist |
| methodName | exist |
| name | Word Search in 2D Board |
| serviceFile | RecursionService.java |

#### Item 6.defaultInput
| Property | Value |
| --- | --- |
| board | _complex array_ |
| word | ABCCED |

##### Item 6.defaultInput.board

###### Item 6.defaultInput.board[0]
**Array items:**
1. A
2. B
3. C
4. E

###### Item 6.defaultInput.board[1]
**Array items:**
1. S
2. F
3. C
4. S

###### Item 6.defaultInput.board[2]
**Array items:**
1. A
2. D
3. E
4. E

### Item 7
| Property | Value |
| --- | --- |
| approach | Start from top-left. Try all four directions recursively. Mark visited cells. Steps: 1. Start from top-left corner (0,0) and try to reach bottom-right corner (n-1,n-1). 2. Use recursion with backtracking to explore all 4 directions: Down(D), Right(R), Up(U), Left(L). 3. Mark current cell as visited (set to 0) to prevent revisiting in current path. 4. Base case: if we reach destination (n-1,n-1), add current path string to result. 5. Try each direction if it's within bounds and cell is not blocked (value = 1). 6. After exploring each direction, restore cell value (set back to 1) for other paths to use. |
| code | public List<String> findPath(int[][] grid) {<br>    int n = grid.length;<br>    List<String> result = new ArrayList<>();<br>    if (grid[0][0] == 0 \|\| grid[n - 1][n - 1] == 0) {<br>        return result;<br>    }<br>    path(grid, 0, 0, "", n, result);<br>    Collections.sort(result);<br>    return result;<br>}<br><br>private void path(int[][] m, int x, int y, String dir, int n, List<String> result) {<br>    if (x == n - 1 && y == n - 1) {<br>        result.add(dir);<br>        return;<br>    }<br>    if (m[x][y] == 0) return;<br>    <br>    m[x][y] = 0;<br>    <br>    if (x < n - 1) path(m, x + 1, y, dir + 'D', n, result);<br>    if (y < n - 1) path(m, x, y + 1, dir + 'R', n, result);<br>    if (x > 0) path(m, x - 1, y, dir + 'U', n, result);<br>    if (y > 0) path(m, x, y - 1, dir + 'L', n, result);<br>    <br>    m[x][y] = 1;<br>} |
| defaultInput | _object_ |
| description | Find all paths for a rat to escape a maze. The rat starts at top-left and must reach bottom-right. It's like finding all routes through a maze. For example, in a 4×4 grid [[1,0,0,0],[1,1,0,1],[0,1,0,0],[1,1,1,1]], one possible path is 'DDRR' (Down, Down, Right, Right). The output should be a list of all possible path strings in lexicographical order (alphabetical order). |
| endpoint | /api/recursion/find-path |
| methodName | findPath |
| name | Rat in a Maze (Find All Paths) |
| serviceFile | RecursionService.java |

#### Item 7.defaultInput
| Property | Value |
| --- | --- |
| grid | _complex array_ |

##### Item 7.defaultInput.grid

###### Item 7.defaultInput.grid[0]
**Array items:**
1. 1
2. 0
3. 0
4. 0

###### Item 7.defaultInput.grid[1]
**Array items:**
1. 1
2. 1
3. 0
4. 1

###### Item 7.defaultInput.grid[2]
**Array items:**
1. 0
2. 1
3. 0
4. 0

###### Item 7.defaultInput.grid[3]
**Array items:**
1. 1
2. 1
3. 1
4. 1

### Item 8
| Property | Value |
| --- | --- |
| approach | Track open and close counts. Add '(' or ')' while maintaining balance. Steps: 1. Use recursion to build valid parentheses strings by tracking open and close counts. 2. Base case: when both open and close counts equal n, we have a complete valid string. 3. We can add '(' if current open count is less than n (haven't used all opening brackets). 4. We can add ')' if current close count is less than open count (maintain validity). 5. Build string character by character, ensuring we never have more ')' than '(' at any point. 6. This ensures all generated strings are well-formed parentheses combinations. |
| code | public List<String> generateParenthesis(int n) {<br>    List<String> result = new ArrayList<>();<br>    generate(0, 0, n, "", result);<br>    return result;<br>}<br><br>private void generate(int open, int close, int n, String current, List<String> result) {<br>    if (open == close && open + close == 2 * n) {<br>        result.add(current);<br>        return;<br>    }<br>    if (open < n) {<br>        generate(open + 1, close, n, current + '(', result);<br>    }<br>    if (close < open) {<br>        generate(open, close + 1, n, current + ')', result);<br>    }<br>} |
| defaultInput | _object_ |
| description | Generate all valid parentheses combinations with n pairs. Valid means every closing bracket has a matching opening bracket before it. It's like creating balanced expressions. For example, when n=3, the output should include: ['((()))', '(()())', '(())()', '()(())', '()()()'], representing all 5 possible valid combinations. When n=2, the output would be ['(())', '()()'], and for n=1, just ['()']. |
| endpoint | /api/recursion/generate-parenthesis |
| methodName | generateParenthesis |
| name | Generate Parentheses |
| serviceFile | RecursionService.java |

#### Item 8.defaultInput
| Property | Value |
| --- | --- |
| n | 3 |

### Item 9
| Property | Value |
| --- | --- |
| approach | Try assigning colors to each node. Check if it's safe before proceeding. Steps: 1. Convert edge list to adjacency list representation for efficient neighbor lookup. 2. Use recursion with backtracking to try assigning each of m colors to each node. 3. For each node, try colors 1 to m and check if assignment is safe. 4. A color is safe if no adjacent node already has that color. 5. If current assignment is safe, recursively color the next node. 6. If we successfully color all n nodes, return true; otherwise backtrack and try next color. |
| code | public boolean graphColoring(int[][] edges, int m, int n) {<br>    List<List<Integer>> adj = new ArrayList<>();<br>    for (int i = 0; i < n; i++) {<br>        adj.add(new ArrayList<>());<br>    }<br>    for (int[] edge : edges) {<br>        adj.get(edge[0]).add(edge[1]);<br>        adj.get(edge[1]).add(edge[0]);<br>    }<br>    int[] colors = new int[n];<br>    return solve6(0, m, n, colors, adj);<br>}<br><br>private boolean solve6(int node, int m, int n, int[] colors, List<List<Integer>> adj) {<br>    if (n == node) return true;<br>    for (int i = 1; i <= m; i++) {<br>        if (isSafe(i, node, colors, adj)) {<br>            colors[node] = i;<br>            if (solve6(node + 1, m, n, colors, adj)) return true;<br>            colors[node] = 0;<br>        }<br>    }<br>    return false;<br>}<br><br>private boolean isSafe(int col, int node, int[] colors, List<List<Integer>> adj) {<br>    for (int neighbor : adj.get(node)) {<br>        if (colors[neighbor] == col) return false;<br>    }<br>    return true;<br>} |
| defaultInput | _object_ |
| description | Check if a graph can be colored with m colors so no adjacent nodes share a color. It's like coloring a map where neighboring regions must be different. For example, with a graph having edges [[0,1],[1,2],[2,0]] (a triangle), m=3, and n=3 nodes, the answer is true because we can color node 0 with color 1, node 1 with color 2, and node 2 with color 3. If m=2 for the same graph, the answer would be false because a triangle requires at least 3 colors to ensure no adjacent nodes have the same color. Return true if the graph can be colored with at most m colors, otherwise false. |
| endpoint | /api/recursion/graph-coloring |
| methodName | graphColoring |
| name | Graph Coloring Problem |
| serviceFile | RecursionService.java |

#### Item 9.defaultInput
| Property | Value |
| --- | --- |
| edges | _complex array_ |
| m | 3 |
| n | 3 |

##### Item 9.defaultInput.edges

###### Item 9.defaultInput.edges[0]
**Array items:**
1. 0
2. 1

###### Item 9.defaultInput.edges[1]
**Array items:**
1. 1
2. 2

###### Item 9.defaultInput.edges[2]
**Array items:**
1. 2
2. 0

### Item 10
| Property | Value |
| --- | --- |
| approach | Try all ways to split the string. Check if each part is a palindrome. Steps: 1. Use recursion with backtracking to try all possible ways to partition the string. 2. At each position, try extending the current substring one character at a time. 3. For each potential substring, check if it's a palindrome using two-pointer technique. 4. If current substring is palindrome, add it to current path and recurse on remaining string. 5. Base case: when we reach end of string, add current path to result. 6. Backtrack by removing last added substring to explore other partitioning possibilities. |
| code | public List<List<String>> partition(String s) {<br>    List<List<String>> res = new ArrayList<>();<br>    List<String> path = new ArrayList<>();<br>    dfs(0, s, path, res);<br>    return res;<br>}<br><br>private void dfs(int index, String s, List<String> path, List<List<String>> res) {<br>    if (index == s.length()) {<br>        res.add(new ArrayList<>(path));<br>        return;<br>    }<br>    for (int i = index; i < s.length(); i++) {<br>        if (isPalindrome(s, index, i)) {<br>            path.add(s.substring(index, i + 1));<br>            dfs(i + 1, s, path, res);<br>            path.remove(path.size() - 1);<br>        }<br>    }<br>}<br><br>private boolean isPalindrome(String s, int start, int end) {<br>    while (start <= end) {<br>        if (s.charAt(start++) != s.charAt(end--))<br>            return false;<br>    }<br>    return true;<br>} |
| defaultInput | _object_ |
| description | Split a string into palindromes. Every part must read the same forward and backward. It's like breaking a word into palindrome pieces. For example, with input string 'aab', the output would be [['a','a','b'], ['aa','b']]. This is because both partitions are valid: ['a','a','b'] (three individual characters, where 'a' and 'a' are palindromes of length 1, and 'b' is a single character) and ['aa','b'] ('aa' is a palindrome of length 2, and 'b' is a single character). For string 'aba', the output would include [['a','b','a'], ['aba']] as 'aba' is itself a palindrome. |
| endpoint | /api/recursion/partition |
| methodName | partition |
| name | Palindrome Partitioning |
| serviceFile | RecursionService.java |

#### Item 10.defaultInput
| Property | Value |
| --- | --- |
| s | aab |

### Item 11
| Property | Value |
| --- | --- |
| approach | Map digits to letters. Build combinations recursively. Steps: 1. Create a mapping from digits (2-9) to their corresponding letters on phone keypad. 2. Use recursion to build all possible letter combinations for the input digits. 3. For each digit, iterate through all its possible letters. 4. Base case: when we've processed all digits, add current combination to result. 5. For each letter of current digit, recursively build combinations with remaining digits. 6. Build string incrementally by appending each chosen letter to current combination. |
| code | public List<String> letterCombinations(String digits) {<br>    List<String> ans = new ArrayList<>();<br>    if (digits.length() == 0) return ans;<br>    helper(digits, ans, 0, "");<br>    return ans;<br>}<br><br>private void helper(String digits, List<String> ans, int index, String current) {<br>    if (index == digits.length()) {<br>        ans.add(current);<br>        return;<br>    }<br>    String s = map[digits.charAt(index) - '0'];<br>    for (int i = 0; i < s.length(); i++) {<br>        helper(digits, ans, index + 1, current + s.charAt(i));<br>    }<br>}<br><br>private final String[] map = {"", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"}; |
| defaultInput | _object_ |
| description | Convert phone digits to all possible letter combinations. Each digit maps to letters on a phone keypad. It's like typing on an old phone where each number has multiple letters. For example, with input '23', the output would be ['ad','ae','af','bd','be','bf','cd','ce','cf']. This is because digit 2 can be 'a', 'b', or 'c', and digit 3 can be 'd', 'e', or 'f', so all possible combinations are listed. With input '2', the output would simply be ['a','b','c']. |
| endpoint | /api/recursion/letter-combinations |
| methodName | letterCombinations |
| name | Letter Combinations of a Phone Number |
| serviceFile | RecursionService.java |

#### Item 11.defaultInput
| Property | Value |
| --- | --- |
| digits | 23 |

### Item 12
| Property | Value |
| --- | --- |
| approach | Use fast exponentiation. For even powers, square the base and halve the exponent. Steps: 1. Use fast exponentiation algorithm with recursion for O(log n) time complexity. 2. Handle negative exponents by taking reciprocal of positive power result. 3. Base cases: x^0 = 1, x^1 = x. 4. For even exponents: x^n = (x^2)^(n/2) - square the base and halve the exponent. 5. For odd exponents: x^n = x * x^(n-1) - multiply by x and recurse with n-1. 6. This divides the problem size by 2 in most cases, leading to logarithmic time complexity. |
| code | public double myPow(double x, int n) {<br>    if (n < 0) {<br>        return 1.0 / power(x, -1L * n);<br>    }<br>    return power(x, n);<br>}<br><br>private double power(double x, long n) {<br>    if (n == 0) return 1.0;<br>    if (n == 1) return x;<br>    if (n % 2 == 0) {<br>        return power(x * x, n / 2);<br>    }<br>    return x * power(x, n - 1);<br>} |
| defaultInput | _object_ |
| description | Calculate x to the power n efficiently. Use a smart method that cuts the work in half each time. It's like multiplying faster by grouping. For example, calculating 2.0^10 would yield 1024.0 (2^10 = 2×2×2×2×2×2×2×2×2×2 = 1024), while 2.0^(-2) would give 0.25 (2^(-2) = 1/2^2 = 1/4 = 0.25). The implementation should achieve logarithmic time complexity using a divide and conquer approach rather than computing multiplication n times linearly. |
| endpoint | /api/recursion/my-pow |
| methodName | myPow |
| name | Power Function (x^n) |
| serviceFile | RecursionService.java |

#### Item 12.defaultInput
| Property | Value |
| --- | --- |
| n | 10 |
| x | 2.0 |

### Item 13
| Property | Value |
| --- | --- |
| approach | For each element, decide to include or exclude it. Try both choices. Steps: 1. Use recursion with backtracking to generate all 2^n possible subsets. 2. At each element, we have two choices: include it in current subset or exclude it. 3. Base case: when we reach end of array, add current subset to result. 4. First recurse excluding current element, then include it and recurse again. 5. Use backtracking to remove element after including it to explore other possibilities. 6. This systematically explores all combinations of including/excluding each element. |
| code | public List<List<Integer>> powerSet(int[] nums) {<br>    List<List<Integer>> ans = new ArrayList<>();<br>    List<Integer> current = new ArrayList<>();<br>    backtrack(0, nums.length, nums, current, ans);<br>    return ans;<br>}<br><br>private void backtrack(int index, int n, int[] nums, List<Integer> current, List<List<Integer>> ans) {<br>    if (index == n) {<br>        ans.add(new ArrayList<>(current));<br>        return;<br>    }<br>    backtrack(index + 1, n, nums, current, ans);<br>    current.add(nums[index]);<br>    backtrack(index + 1, n, nums, current, ans);<br>    current.remove(current.size() - 1);<br>} |
| defaultInput | _object_ |
| description | Find all possible subsets of an array. A subset is any combination of elements, including the empty set. It's like listing all ways to pick items from a collection. For example, with input [1,2,3], the output would be [[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]]. This includes the empty set [], all individual elements [1], [2], [3], all pairs [1,2], [1,3], [2,3], and the full set [1,2,3]. For n elements, there will be 2^n total subsets. |
| endpoint | /api/recursion/power-set |
| methodName | powerSet |
| name | Power Set (All Subsets) |
| serviceFile | RecursionService.java |

#### Item 13.defaultInput
| Property | Value |
| --- | --- |
| nums | [1, 2, 3] |

### Item 14
| Property | Value |
| --- | --- |
| approach | Place queens row by row. Check if each position is safe. Steps: 1. Use recursion with backtracking to place queens row by row on the chessboard. 2. For each row, try placing a queen in each column and check if position is safe. 3. A position is safe if no other queen can attack it (no conflicts in column, diagonal, anti-diagonal). 4. Base case: if we've successfully placed queens in all n rows, add board configuration to result. 5. After placing a queen, recursively try to place remaining queens in subsequent rows. 6. If placement fails, backtrack by removing queen and trying next column position. |
| code | public List<List<String>> solveNQueens(int n) {<br>    List<List<String>> result = new ArrayList<>();<br>    char[][] board = new char[n][n];<br>    for (int i = 0; i < n; i++) {<br>        Arrays.fill(board[i], '.');<br>    }<br>    solveNQueensHelper(0, board, result);<br>    return result;<br>}<br><br>private void solveNQueensHelper(int row, char[][] board, List<List<String>> result) {<br>    if (row == board.length) {<br>        List<String> solution = new ArrayList<>();<br>        for (char[] rowArray : board) {<br>            solution.add(new String(rowArray));<br>        }<br>        result.add(solution);<br>        return;<br>    }<br>    <br>    for (int col = 0; col < board.length; col++) {<br>        if (isNQueensSafe(board, row, col)) {<br>            board[row][col] = 'Q';<br>            solveNQueensHelper(row + 1, board, result);<br>            board[row][col] = '.';<br>        }<br>    }<br>}<br><br>private boolean isNQueensSafe(char[][] board, int row, int col) {<br>    for (int i = 0; i < row; i++) {<br>        if (board[i][col] == 'Q') return false;<br>    }<br>    <br>    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {<br>        if (board[i][j] == 'Q') return false;<br>    }<br>    <br>    for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {<br>        if (board[i][j] == 'Q') return false;<br>    }<br>    <br>    return true;<br>} |
| defaultInput | _object_ |
| description | Place n queens on an n×n chessboard so none attack each other. Queens attack horizontally, vertically, and diagonally. It's like solving a puzzle where queens must stay safe. For example, for n=4, one possible solution is [['.Q..', '...Q', 'Q...', '..Q.']], visualized as: .Q.. ...Q Q... ..Q. For n=4, there are 2 distinct solutions total. |
| endpoint | /api/recursion/solve-n-queens |
| methodName | solveNQueens |
| name | N-Queens Problem |
| serviceFile | RecursionService.java |

#### Item 14.defaultInput
| Property | Value |
| --- | --- |
| n | 4 |

### Item 15
| Property | Value |
| --- | --- |
| approach | Find empty cells. Try digits 1-9. Check if valid. Steps: 1. Use recursion with backtracking to fill empty cells one by one. 2. Scan board from top-left to find first empty cell (marked with '.'). 3. For each empty cell, try placing digits 1-9 and check if placement is valid. 4. A placement is valid if digit doesn't appear in same row, column, or 3x3 sub-box. 5. If placement is valid, place digit and recursively solve remaining puzzle. 6. If recursive call succeeds, puzzle is solved; otherwise backtrack by removing digit and try next. |
| code | public char[][] solveSudoku(char[][] board) {<br>    solve(board);<br>    return board;<br>}<br><br>private boolean solve(char[][] board) {<br>    for (int i = 0; i < 9; i++) {<br>        for (int j = 0; j < 9; j++) {<br>            if (board[i][j] == '.') {<br>                for (char c = '1'; c <= '9'; c++) {<br>                    if (isSudokuSafe(board, i, j, c)) {<br>                        board[i][j] = c;<br>                        if (solve(board))<br>                            return true;<br>                        else<br>                            board[i][j] = '.';<br>                    }<br>                }<br>                return false;<br>            }<br>        }<br>    }<br>    return true;<br>}<br><br>private boolean isSudokuSafe(char[][] board, int row, int col, char c) {<br>    for (int i = 0; i < 9; i++) {<br>        if (board[i][col] == c)<br>            return false;<br>        if (board[row][i] == c)<br>            return false;<br>        if (board[3 * (row / 3) + i / 3][3 * (col / 3) + i % 3] == c)<br>            return false;<br>    }<br>    return true;<br>} |
| defaultInput | _object_ |
| description | Solve a Sudoku puzzle by filling empty cells. Each row, column, and 3×3 box must have digits 1-9 exactly once. It's like solving a number puzzle with strict rules. For example, given a board with some initial values like '5' in the top-left cell and '3' next to it, your solution should find a valid filling for all empty cells that satisfies all Sudoku constraints. |
| endpoint | /api/recursion/solve-sudoku |
| methodName | solveSudoku |
| name | Sudoku Solver |
| serviceFile | RecursionService.java |

#### Item 15.defaultInput
| Property | Value |
| --- | --- |
| board | _complex array_ |

##### Item 15.defaultInput.board

###### Item 15.defaultInput.board[0]
**Array items:**
1. 5
2. 3
3. .
4. .
5. 7
6. .
7. .
8. .
9. .

###### Item 15.defaultInput.board[1]
**Array items:**
1. 6
2. .
3. .
4. 1
5. 9
6. 5
7. .
8. .
9. .

###### Item 15.defaultInput.board[2]
**Array items:**
1. .
2. 9
3. 8
4. .
5. .
6. .
7. .
8. 6
9. .

###### Item 15.defaultInput.board[3]
**Array items:**
1. 8
2. .
3. .
4. .
5. 6
6. .
7. .
8. .
9. 3

###### Item 15.defaultInput.board[4]
**Array items:**
1. 4
2. .
3. .
4. 8
5. .
6. 3
7. .
8. .
9. 1

###### Item 15.defaultInput.board[5]
**Array items:**
1. 7
2. .
3. .
4. .
5. 2
6. .
7. .
8. .
9. 6

###### Item 15.defaultInput.board[6]
**Array items:**
1. .
2. 6
3. .
4. .
5. .
6. .
7. 2
8. 8
9. .

###### Item 15.defaultInput.board[7]
**Array items:**
1. .
2. .
3. .
4. 4
5. 1
6. 9
7. .
8. .
9. 5

###### Item 15.defaultInput.board[8]
**Array items:**
1. .
2. .
3. .
4. .
5. 8
6. .
7. .
8. 7
9. 9

### Item 16
| Property | Value |
| --- | --- |
| approach | Sort first. Skip duplicates at the same level. Steps: 1. Sort the input array first to handle duplicates systematically. 2. Use recursion with backtracking, similar to generating power set but with duplicate handling. 3. Add current subset to result at beginning of each recursive call (including empty subset). 4. For each remaining element, decide whether to include it in current subset. 5. Skip duplicate elements at same recursion level using: if (i > index && nums[i] == nums[i-1]) continue. 6. This ensures we generate each unique subset exactly once even with duplicate input elements. |
| code | public List<List<Integer>> subsetsWithDup(int[] nums) {<br>    List<List<Integer>> result = new ArrayList<>();<br>    Arrays.sort(nums);<br>    subsetsWithDupHelper(0, nums, new ArrayList<>(), result);<br>    return result;<br>}<br><br>private void subsetsWithDupHelper(int index, int[] nums, List<Integer> current, List<List<Integer>> result) {<br>    result.add(new ArrayList<>(current));<br>    <br>    for (int i = index; i < nums.length; i++) {<br>        if (i > index && nums[i] == nums[i - 1]) continue;<br>        current.add(nums[i]);<br>        subsetsWithDupHelper(i + 1, nums, current, result);<br>        current.remove(current.size() - 1);<br>    }<br>} |
| defaultInput | _object_ |
| description | Find all unique subsets when the array has duplicates. Skip duplicate subsets. It's like listing all ways to pick items, but don't repeat identical combinations. For example, with input [1,2,2], the output would be [[], [1], [2], [1,2], [2,2], [1,2,2]]. Note that [2] appears only once in the output even though there are two 2's in the input, and [1,2] represents including the first 2. In contrast, [2,2] means including both 2's. With input [1,2,2,3], possible subsets would include [], [1], [2], [3], [1,2], [1,3], [2,3], [2,2], [1,2,2], [2,2,3], [1,2,3], [1,2,2,3]. |
| endpoint | /api/recursion/subsets-with-dup |
| methodName | subsetsWithDup |
| name | Subsets With Duplicates |
| serviceFile | RecursionService.java |

#### Item 16.defaultInput
| Property | Value |
| --- | --- |
| nums | [1, 2, 2] |

### Item 17
| Property | Value |
| --- | --- |
| approach | Include or exclude each element. Track the sum. Steps: 1. Use recursion to generate all possible subsets and collect their sums. 2. At each element, we have two choices: include it in current sum or exclude it. 3. Base case: when we reach end of array, add current accumulated sum to result list. 4. First recurse including current element (add to sum), then recurse excluding it (keep sum same). 5. This generates all 2^n possible subset sums including empty subset (sum = 0). 6. The recursive tree explores all combinations of including/excluding each element. |
| code | public List<Integer> subsetSums(int[] nums) {<br>    List<Integer> ans = new ArrayList<>();<br>    func(0, 0, nums, ans);<br>    return ans;<br>}<br><br>private void func(int ind, int sum, int[] nums, List<Integer> ans) {<br>    if (ind == nums.length) {<br>        ans.add(sum);<br>        return;<br>    }<br>    func(ind + 1, sum + nums[ind], nums, ans);<br>    func(ind + 1, sum, nums, ans);<br>} |
| defaultInput | _object_ |
| description | Find all possible sums you can make from subsets of the array. It's like listing all totals you can get by picking different combinations. For example, with input [1,2,3], the output would be [0,1,2,3,3,4,5,6]. This is because: empty subset [] sums to 0, subset [1] sums to 1, subset [2] sums to 2, subset [3] sums to 3, subset [1,2] sums to 3, subset [1,3] sums to 4, subset [2,3] sums to 5, and subset [1,2,3] sums to 6. For n elements, there will be 2^n different subset sums (though some values may be repeated). |
| endpoint | /api/recursion/subset-sums |
| methodName | subsetSums |
| name | Subset Sums |
| serviceFile | RecursionService.java |

#### Item 17.defaultInput
| Property | Value |
| --- | --- |
| nums | [1, 2, 3] |