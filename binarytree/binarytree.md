# Binary Tree Developer Handbook

## Standard Traversal Techniques

### Inorder Traversal
#### Description
Return the inorder traversal of a binary tree. In inorder, you visit left subtree first, then the root, then the right subtree (Left-Root-Right). It's like reading a book: left pages, then the middle, then right pages. For example, given a binary tree with root value 1, right child 2, and its left child 3, the inorder traversal would be [1, 3, 2]. This traversal is particularly important because it visits nodes in ascending order in a binary search tree.

#### Approach
Follow the Left-Root-Right pattern recursively. Process left first, then current node, then right. Steps: 1. Use recursive depth-first traversal following Left-Root-Right pattern. 2. Base case: if current node is null, return (end of subtree). 3. First recursively traverse the left subtree. 4. Then visit (process) the current node by adding its value to result. 5. Finally recursively traverse the right subtree. 6. This order ensures values are collected in ascending order for BST.

#### Default Input
```
root.data = 1
root.right.data = 2
root.right.left.data = 3
```

#### Code
```java
public List<Integer> inorderTraversal(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    inorderHelper(root, result);
    return result;
}

private void inorderHelper(TreeNode node, List<Integer> result) {
    if (node == null) return;
    inorderHelper(node.left, result);
    result.add(node.data);
    inorderHelper(node.right, result);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Preorder Traversal
#### Description
Return the preorder traversal of a binary tree. In preorder, you visit the root first, then left subtree, then right subtree (Root-Left-Right). It's like reading a book starting from the cover, then left pages, then right pages. For example, given a binary tree with root value 1, left child 2, and right child 3, the preorder traversal would be [1, 2, 3]. This traversal is useful for creating a copy of the tree or for prefix expression of an expression tree.

#### Approach
Follow the Root-Left-Right pattern recursively. Process the current node first, then its children. Steps: 1. Use recursive depth-first traversal following Root-Left-Right pattern. 2. Base case: if current node is null, return (end of subtree). 3. First visit (process) the current node by adding its value to result. 4. Then recursively traverse the left subtree. 5. Finally recursively traverse the right subtree. 6. This pattern processes parent before children, useful for tree reconstruction.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public List<Integer> preorderTraversal(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    preorderHelper(root, result);
    return result;
}

private void preorderHelper(TreeNode node, List<Integer> result) {
    if (node == null) return;
    result.add(node.data);
    preorderHelper(node.left, result);
    preorderHelper(node.right, result);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Postorder Traversal
#### Description
Return the postorder traversal of a binary tree. In postorder, you visit left subtree first, then right subtree, then the root (Left-Right-Root). It's like cleaning up children's rooms before cleaning your own. For example, given a binary tree with root value 1, left child 2, and right child 3, the postorder traversal would be [2, 3, 1]. This traversal is essential for deletion operations as it processes children before their parents and is used in mathematical expressions where operators follow their operands.

#### Approach
Follow the Left-Right-Root pattern recursively. Process children first, then the parent. Steps: 1. Use recursive depth-first traversal following Left-Right-Root pattern. 2. Base case: if current node is null, return (end of subtree). 3. First recursively traverse the left subtree. 4. Then recursively traverse the right subtree. 5. Finally visit (process) the current node by adding its value to result. 6. This pattern processes children before parent, useful for deletion operations.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public List<Integer> postorderTraversal(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    postorderHelper(root, result);
    return result;
}

private void postorderHelper(TreeNode node, List<Integer> result) {
    if (node == null) return;
    postorderHelper(node.left, result);
    postorderHelper(node.right, result);
    result.add(node.data);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Level Order Traversal
#### Description
Return the level order traversal of a binary tree (also known as breadth-first traversal). The function should return nodes level by level from top to bottom. It's like reading a tree row by row, like reading lines in a book. For example, given a tree with root value 3, left child 9, and right child 20 (which has children 15 and 7), the level order traversal would be [[3], [9, 20], [15, 7]]. Level order traversal is useful for problems requiring processing nodes based on their distance from the root.

#### Approach
Use a queue to process nodes level by level. Process all nodes at the current level before moving to the next. Steps: 1. Use BFS (Breadth-First Search) with a queue to traverse level by level. 2. Initialize queue with root node if it exists. 3. For each level, record current queue size to process exactly that many nodes. 4. Process all nodes at current level: poll from queue and add to current level list. 5. For each processed node, add its children to queue for next level. 6. Add completed level to result and continue until queue is empty.

#### Default Input
```
root.data = 3
root.left.data = 9
root.right.data = 20
root.right.left.data = 15
root.right.right.data = 7
```

#### Code
```java
public List<List<Integer>> levelOrderTraversal(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.data);
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

### Zigzag Level Order Traversal
#### Description
Return the zigzag level order traversal - process nodes level by level, alternating between left-to-right and right-to-left. It's like reading lines in a book, but alternating which direction you read each line. For example, in a tree with root 3, left child 9, and right child 20 (with left child 15 and right child 7), the zigzag level order traversal would be [[3], [20, 9], [15, 7]]. The first level (root) is traversed from left to right, the second level from right to left, the third level from left to right, and so on.

#### Approach
Use level-order traversal with a direction flag. Add nodes to the front of the list for right-to-left, to the end for left-to-right. Steps: 1. Use level-order traversal with direction tracking. 2. Key implementation details: a. Use a queue for level-order traversal. b. Use boolean flag to track traversal direction. c. For each level: If left-to-right: add nodes at end of current level list. If right-to-left: add nodes at beginning of current level list. 3. Algorithm steps: a. Initialize queue with root and direction flag. b. For each level: Get level size, Process all nodes at current level, Add nodes based on direction, Toggle direction for next level. 4. Example with tree [3,9,20,null,null,15,7]: Level 1 (L→R): [3]. Level 2 (R→L): [20,9]. Level 3 (L→R): [15,7]. 5. Time Complexity: O(N) - visit each node once. 6. Space Complexity: O(W) - W is maximum width of tree. 7. Alternative: Could use two stacks, but queue is simpler.

#### Default Input
```
root.data = 3
root.left.data = 9
root.right.data = 20
root.right.left.data = 15
root.right.right.data = 7
```

#### Code
```java
public List<List<Integer>> zigzagLevelOrder(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    boolean leftToRight = true;
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            if (leftToRight) {
                level.add(node.data);
            } else {
                level.add(0, node.data);
            }
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
        leftToRight = !leftToRight;
    }
    return result;
}
```

### Build Tree from Inorder and Postorder
#### Description
Build a binary tree from its inorder and postorder traversals. The last element of postorder is always the root, and its position in inorder splits the tree into left and right parts. It's like reconstructing a puzzle from two different views. For example, given inorder traversal [9, 3, 15, 20, 7] and postorder traversal [9, 15, 7, 20, 3], you should construct a tree with root 3, left child 9, and right child 20 (with left child 15 and right child 7). The key insight is that the last element of the postorder traversal is always the root, and its position in the inorder traversal divides the tree into left and right subtrees.

#### Approach
Use the last element of postorder as root, find it in inorder to split into left and right subtrees, then recurse. Steps: 1. Use recursion with efficient node location using HashMap. 2. Key insights: a. Last element of postorder is always the root. b. Root's position in inorder divides into left and right subtrees. c. Size of left subtree in postorder equals size in inorder. 3. Algorithm steps: a. Create HashMap of inorder values to indices for O(1) lookup. b. For each subtree construction: Get root value from end of postorder range, Find root's position in inorder using HashMap, Calculate sizes of left and right subtrees, Recursively build left and right subtrees. 4. Example with inorder=[9,3,15,20,7], postorder=[9,15,7,20,3]: Root is 3 (last in postorder). In inorder: [9] [3] [15,20,7] → left size=1, right size=3. Left subtree: inorder=[9], postorder=[9]. Right subtree: inorder=[15,20,7], postorder=[15,7,20]. 5. Time Complexity: O(N) with HashMap, O(N²) without. 6. Space Complexity: O(N) for HashMap + recursion stack. 7. Handle edge cases: empty arrays, single node trees.

#### Default Input
```
inorder = [9, 3, 15, 20, 7]
postorder = [9, 15, 7, 20, 3]
```

#### Code
```java
public BinaryTreeResponse.TreeNodeDTO buildTree(int[] inorder, int[] postorder) {
    Map<Integer, Integer> inorderMap = new HashMap<>();
    for (int i = 0; i < inorder.length; i++) {
        inorderMap.put(inorder[i], i);
    }
    TreeNode root = buildTreeHelper(inorder, postorder, 0, inorder.length - 1, 0, postorder.length - 1, inorderMap);
    return toDTO(root);
}
```

### Boundary Traversal
#### Description
Return the boundary traversal - all nodes on the edge of the tree going counter-clockwise. It includes: root, left boundary (no leaves), all leaves, and right boundary (no leaves, bottom to top). It's like walking around the perimeter of a property. For example, in a tree with root 1, left child 2 (with left child 4 and right child 5), and right child 3 (with right child 6), the boundary traversal would be [1, 2, 4, 5, 6, 3].

#### Approach
Break it into four parts: root, left boundary, leaves, and right boundary. Process each part separately. Steps: 1. Break down the traversal into four distinct parts. 2. Key components: a. Root node (handled separately). b. Left boundary (excluding leaves). c. All leaf nodes (left to right). d. Right boundary (excluding leaves, in reverse order). 3. Algorithm steps: a. Add root to result. b. Process left boundary: Follow leftmost path, add non-leaf nodes. If no left child, try right child. c. Add all leaf nodes using inorder traversal. d. Process right boundary in reverse: Store nodes in stack or reverse final list. Follow rightmost path, add non-leaf nodes. 4. Example with tree [1,2,3,4,5,null,6]: Root: 1. Left boundary: 2. Leaves: 4,5,6. Right boundary (reverse): 3. Final result: [1,2,4,5,6,3]. 5. Time Complexity: O(N) - visit each node at most twice. 6. Space Complexity: O(H) for recursion. 7. Handle special cases: single node, skewed trees.

#### Default Input
```
root.data = 1
root.left.data = 2
root.left.left.data = 4
root.left.right.data = 5
root.right.data = 3
root.right.right.data = 6
```

#### Code
```java
public List<Integer> boundaryTraversal(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    result.add(root.data);
    addLeftBoundary(root.left, result);
    addLeaves(root.left, result);
    addLeaves(root.right, result);
    addRightBoundary(root.right, result);
    return result;
}
```

## Structural Metrics and Properties

### Maximum Depth of Binary Tree
#### Description
Find the maximum depth (or height) of a binary tree. The maximum depth is the number of nodes along the longest path from the root to the farthest leaf. It's like finding the deepest level in a building. For example, given a binary tree with root value 3, left child 9, and right child 20 (which has children 15 and 7), the maximum depth would be 3. The calculation is: level of root (1) + the maximum of depth of left subtree (1) and depth of right subtree (2) = 1 + 2 = 3.

#### Approach
For each node, the depth is 1 plus the maximum depth of its children. Recursively calculate this for all nodes. Steps: 1. Use recursive approach where depth = 1 + maximum depth of left and right subtrees. 2. Base case: if node is null, return depth 0. 3. Recursively calculate depth of left subtree. 4. Recursively calculate depth of right subtree. 5. Return 1 (current node) + max(leftDepth, rightDepth). 6. The recursion naturally explores all paths and finds the longest one.

#### Default Input
```
root.data = 3
root.left.data = 9
root.right.data = 20
root.right.left.data = 15
root.right.right.data = 7
```

#### Code
```java
public int maxDepth(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    return maxDepthHelper(root);
}

private int maxDepthHelper(TreeNode node) {
    if (node == null) return 0;
    return Math.max(maxDepthHelper(node.left), maxDepthHelper(node.right)) + 1;
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Check if Binary Tree is Balanced
#### Description
Check if a binary tree is height-balanced. A balanced tree means the two subtrees of every node never differ in depth by more than 1. It's like checking if a building is stable - no side should be much taller than the other. For example, a tree with root 3, left child 9, and right child 20 (with left child 15 and right child 7) is balanced because the depth of the left subtree (1) and right subtree (2) differ by only 1. However, a tree with root 1, left child 2 (with left child 3 and left child 4), and no right child would be unbalanced because the depth of the left subtree (3) and right subtree (0) differ by more than 1.

#### Approach
Check balance while calculating height in one pass. If any subtree is unbalanced, return -1. Otherwise return the height. Steps: 1. Use optimized approach that checks balance while calculating height in single pass. 2. Return -1 as signal for unbalanced tree, otherwise return actual height. 3. For each node, recursively get heights of left and right subtrees. 4. If either subtree is unbalanced (returns -1), propagate -1 upward. 5. If height difference between subtrees > 1, current subtree is unbalanced, return -1. 6. Otherwise return 1 + max(leftHeight, rightHeight) for current subtree height.

#### Default Input
```
root.data = 3
root.left.data = 9
root.right.data = 20
root.right.left.data = 15
root.right.right.data = 7
```

#### Code
```java
public boolean isBalanced(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    return isBalancedHelper(root) != -1;
}

private int isBalancedHelper(TreeNode node) {
    if (node == null) return 0;
    
    int leftHeight = isBalancedHelper(node.left);
    if (leftHeight == -1) return -1;
    
    int rightHeight = isBalancedHelper(node.right);
    if (rightHeight == -1) return -1;
    
    if (Math.abs(leftHeight - rightHeight) > 1) return -1;
    
    return Math.max(leftHeight, rightHeight) + 1;
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Check if Two Trees are Same
#### Description
Check if two binary trees are identical. They must have the same structure and the same values at corresponding positions. It's like comparing two family trees to see if they're exactly the same. For example, two trees both with root value 1 and left child 2 would be identical. However, if one tree has root 1, left child 2, and the other has root 1, right child 2, they would not be identical despite having the same values, as their structure differs.

#### Approach
Compare trees node by node recursively. Both nodes must match, and both their left and right subtrees must be identical. Steps: 1. Use recursive approach to compare trees node by node. 2. Base case: if both nodes are null, they are identical (return true). 3. If one node is null and other is not, they are different (return false). 4. If both nodes exist, compare their values for equality. 5. Recursively check if left subtrees are same AND right subtrees are same. 6. Return true only if current nodes match AND both subtrees are identical.

#### Default Input
```
p.data = 1
p.left.data = 2
q.data = 1
q.left.data = 2
```

#### Code
```java
public boolean isSameTree(BinaryTreeResponse.TreeNodeDTO pDto, BinaryTreeResponse.TreeNodeDTO qDto) {
    TreeNode p = fromDTO(pDto);
    TreeNode q = fromDTO(qDto);
    return isSameTreeHelper(p, q);
}

private boolean isSameTreeHelper(TreeNode p, TreeNode q) {
    if (p == null && q == null) return true;
    if (p == null || q == null) return false;
    return p.data == q.data && 
           isSameTreeHelper(p.left, q.left) && 
           isSameTreeHelper(p.right, q.right);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Check if Binary Tree is Symmetric
#### Description
Check if a binary tree is symmetric - a mirror image of itself. A tree is symmetric if its left subtree is a mirror reflection of its right subtree. It's like checking if a tree looks the same when reflected in a mirror. For example, a tree with root 1, left child 2 (with left child 3 and right child 4), and right child 2 (with left child 4 and right child 3) is symmetric. The symmetry check compares left.left with right.right and left.right with right.left to ensure they form mirror images.

#### Approach
Compare the left and right subtrees as mirror images. For mirrors, left's left should match right's right, and left's right should match right's left. Steps: 1. A tree is symmetric if left and right subtrees are mirror images of each other. 2. Check symmetry by comparing left subtree with right subtree using helper function. 3. For two subtrees to be mirrors: left.data == right.data. 4. left's left subtree should mirror right's right subtree. 5. left's right subtree should mirror right's left subtree. 6. Handle null cases: both null = symmetric, one null = not symmetric.

#### Default Input
```
root.data = 1
root.left.data = 2
root.left.left.data = 3
root.left.right.data = 4
root.right.data = 2
root.right.left.data = 4
root.right.right.data = 3
```

#### Code
```java
public boolean isSymmetric(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    if (root == null) return true;
    return isSymmetricHelper(root.left, root.right);
}

private boolean isSymmetricHelper(TreeNode left, TreeNode right) {
    if (left == null && right == null) return true;
    if (left == null || right == null) return false;
    return left.data == right.data && 
           isSymmetricHelper(left.left, right.right) && 
           isSymmetricHelper(left.right, right.left);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Diameter of Binary Tree
#### Description
Find the diameter of a binary tree - the longest path between any two nodes. This path may or may not pass through the root. It's like finding the longest distance between any two points in a network. For example, in a tree with root 1, left child 2, and right child 3, the diameter is 2 (the path from node 2 to node 3). In a more complex tree with root 1, left child 2 (with left child 4 and right child 5), and right child 3, the diameter is 3 (the path from node 4 to node 5 through node 2). The calculation involves finding the maximum sum of left and right subtree heights for each node.

#### Approach
For each node, the diameter through it is left_height + right_height. Calculate heights recursively and track the maximum diameter found. Steps: 1. Use a recursive approach that calculates height while tracking maximum diameter. 2. For each node, the potential diameter through it is left_height + right_height. 3. Key implementation details: a. Use a single recursive function that returns height but updates diameter. b. Maintain diameter as a global variable (array of size 1 in Java). c. For each node, calculate: Left subtree height, Right subtree height, Update max diameter if current path is longer, Return max height of left/right + 1. 4. Example with tree [1,2,3,4,5]: At leaf nodes 4,5: height=0, diameter=0. At node 2: left_height=1, right_height=1, diameter=2. At root 1: left_height=2, right_height=1, diameter=3. 5. Time Complexity: O(N) - visit each node once. 6. Space Complexity: O(H) - recursion stack depth equals tree height. 7. The approach is optimal as we need to visit each node at least once.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public int diameterOfBinaryTree(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    int[] diameter = {0};
    diameterHelper(root, diameter);
    return diameter[0];
}

private int diameterHelper(TreeNode node, int[] diameter) {
    if (node == null) return 0;
    
    int leftHeight = diameterHelper(node.left, diameter);
    int rightHeight = diameterHelper(node.right, diameter);
    
    diameter[0] = Math.max(diameter[0], leftHeight + rightHeight);
    
    return Math.max(leftHeight, rightHeight) + 1;
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Maximum Path Sum
#### Description
Find the maximum path sum in a binary tree. A path is a sequence of connected nodes, and the path may start and end anywhere. It's like finding the most profitable route through a network. For example, in a tree with root 1, left child 2, and right child 3, the maximum path sum is 6 (the path 2 -> 1 -> 3). For a tree with root -10, left child 9, and right child 20 (with left child 15 and right child 7), the maximum path sum is 42 (the path 15 -> 20 -> 7).

#### Approach
For each node, consider paths through it: node alone, node + left, node + right, or node + both. Use max with 0 to ignore negative paths. Steps: 1. Use a recursive approach that handles both negative and positive values. 2. For each node, consider four possibilities: a. Node alone, b. Node + left path, c. Node + right path, d. Node + both paths (complete path through node). 3. Key implementation details: a. Use global variable to track maximum path sum. b. For each node recursively calculate: Best path sum from left (max with 0 to handle negatives), Best path sum from right (max with 0), Update global max with complete path through node, Return best single path (node + max(left,right)). 4. Example with tree [-10,9,20,null,null,15,7]: At leaf 15: return 15, max=15. At leaf 7: return 7, max=15. At node 20: path=42 (15+20+7), return 35 (20+15). Final result = 42. 5. Time Complexity: O(N) for single tree traversal. 6. Space Complexity: O(H) for recursion stack. 7. Handle negative values by taking max with 0 when calculating paths.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public int findMaxPathSum(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    int[] maxSum = {Integer.MIN_VALUE};
    maxPathSumHelper(root, maxSum);
    return maxSum[0];
}

private int maxPathSumHelper(TreeNode node, int[] maxSum) {
    if (node == null) return 0;
    
    int leftSum = Math.max(0, maxPathSumHelper(node.left, maxSum));
    int rightSum = Math.max(0, maxPathSumHelper(node.right, maxSum));
    
    maxSum[0] = Math.max(maxSum[0], node.data + leftSum + rightSum);
    
    return node.data + Math.max(leftSum, rightSum);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

## Advanced/View Traversal

### Right Side View
#### Description
Return the right side view of a binary tree - what you'd see if you stood to the right and looked at it. It returns the rightmost node at each level. It's like looking at a building from the side and seeing only the rightmost part of each floor. For example, in a tree with root 1, left child 2, and right child 3, the right side view would be [1, 3]. For a tree with root 1, left child 2 (with right child 5), and right child 3 (with right child 4), the right side view would be [1, 3, 4].

#### Approach
Use level-order traversal and take the last node at each level. That's your rightmost node. Steps: 1. Use level-order traversal (BFS) to process nodes level by level. 2. Key implementation details: a. Use a queue to maintain nodes at current level. b. Track size of each level to identify rightmost node. c. For each level: Process all nodes in current level, Add last node's value to result, Queue up next level's nodes. 3. Algorithm steps: a. Initialize queue with root and result list. b. While queue not empty: Get current level size, Process all nodes at this level, Add last node to result, Add children to queue. 4. Example with tree [1,2,3,null,5,null,4]: Level 1: [1] → add 1. Level 2: [2,3] → add 3. Level 3: [5,4] → add 4. Result: [1,3,4]. 5. Time Complexity: O(N) - visit each node once. 6. Space Complexity: O(W) - W is maximum width of tree. 7. Alternative: Could use DFS with level tracking, but BFS is more intuitive.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public List<Integer> rightSideView(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            if (i == levelSize - 1) {
                result.add(node.data);
            }
            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }
    return result;
}
```

### All Root to Leaf Paths
#### Description
Return all paths from the root to every leaf node. A leaf has no children. Each path should be a string with values connected by '->'. It's like listing all routes from the start to every destination. For example, in a tree with root 1, left child 2 (with left child 3 and right child 4), and right child 5, the function would return ["1->2->3", "1->2->4", "1->5"]. This problem tests your ability to use depth-first search (DFS) to explore all possible paths in a tree.

#### Approach
Use DFS to explore all paths. When you reach a leaf, save the current path. Steps: 1. Use DFS with path tracking to find all root-to-leaf paths. 2. Key implementation details: a. Maintain current path as a string during traversal. b. Add path delimiters ('->') between nodes. c. When reaching a leaf node, add complete path to result. 3. Algorithm steps: a. Base case: if node is null, return. b. Add current node to path string. c. If current node is leaf (no children), add path to result. d. Otherwise, recursively traverse left and right subtrees. 4. Example with tree [1,2,3,4,5]: Start at root 1: path='1'. Go left to 2: path='1->2'. Go left to 4: path='1->2->4', add to result. Backtrack, go right to 5: path='1->2->5', add to result. Backtrack, go right to 3: path='1->3', add to result. 5. Time Complexity: O(N) - visit each node once. 6. Space Complexity: O(H) for recursion, O(N) for storing paths. 7. Handle empty string case separately for first node.

#### Default Input
```
root.data = 1
root.left.data = 2
root.left.left.data = 3
root.left.right.data = 4
root.right.data = 5
```

#### Code
```java
public List<String> allRootToLeafPaths(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<String> result = new ArrayList<>();
    if (root == null) return result;
    rootToLeafHelper(root, "", result);
    return result;
}

private void rootToLeafHelper(TreeNode node, String path, List<String> result) {
    if (node == null) return;
    
    String currentPath = path.isEmpty() ? String.valueOf(node.data) : path + "->" + node.data;
    
    if (node.left == null && node.right == null) {
        result.add(currentPath);
        return;
    }
    
    rootToLeafHelper(node.left, currentPath, result);
    rootToLeafHelper(node.right, currentPath, result);
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Bottom View
#### Description
Return the bottom view of a binary tree - nodes visible when looking from the bottom. Nodes at the same horizontal distance override each other, with the lower level node being visible. It's like looking up at a tree and seeing only the bottommost nodes at each horizontal position. For example, in a tree with root 20, left child 8 (with left child 5 and right child 3 which has left child 10 and right child 14), and right child 22 (with right child 25), the bottom view would be [5, 10, 3, 14, 25]. This requires tracking horizontal distance from the root and keeping only the deepest node at each horizontal position.

#### Approach
Use level-order traversal with horizontal distance tracking. Always update the map with the latest node at each distance (deeper nodes overwrite shallower ones). Steps: 1. Use level order traversal with horizontal distance tracking. 2. Key implementation details: a. Use TreeMap to maintain nodes sorted by horizontal distance. b. Use Queue with Pair(node, distance) for level traversal. c. Always update map with latest node at each distance. 3. Algorithm steps: a. Initialize TreeMap (distance → node value) and Queue. b. For each node in level order: Update map with current node (overwriting any previous), Add left child with distance-1, Add right child with distance+1. c. Return map values in order. 4. Example with tree [20,8,22,5,3,null,25]: Root 20 at d=0. Level 1: 8(d=-1), 22(d=1). Level 2: 5(d=-2), 3(d=0), 25(d=2). Final map: {-2:5, -1:10, 0:3, 1:14, 2:25}. 5. Time Complexity: O(N log W) where W is width of tree. 6. Space Complexity: O(W) for queue and map. 7. TreeMap ensures horizontal order in result.

#### Default Input
```
root.data = 20
root.left.data = 8
root.left.left.data = 5
root.left.right.data = 3
root.left.right.left.data = 10
root.left.right.right.data = 14
root.right.data = 22
root.right.right.data = 25
```

#### Code
```java
public List<Integer> bottomView(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Map<Integer, Integer> map = new TreeMap<>();
    Queue<Pair> queue = new LinkedList<>();
    queue.offer(new Pair(root, 0));
    while (!queue.isEmpty()) {
        Pair pair = queue.poll();
        TreeNode node = pair.node;
        int hd = pair.horizontalDistance;
        map.put(hd, node.data);
        if (node.left != null) {
            queue.offer(new Pair(node.left, hd - 1));
        }
        if (node.right != null) {
            queue.offer(new Pair(node.right, hd + 1));
        }
    }
    for (int val : map.values()) {
        result.add(val);
    }
    return result;
}
```

### Top View
#### Description
Return the top view of a binary tree - nodes visible when looking from the top. Only the first node encountered at each horizontal distance is visible. It's like looking down at a tree and seeing only the topmost nodes at each horizontal position. For example, in a tree with root 1, left child 2, and right child 3, the top view would be [2, 1, 3]. In a more complex tree with root 1, left child 2 (with left child 4 and right child 5), and right child 3 (with left child 6 and right child 7), the top view would be [4, 2, 1, 3, 7]. This requires level order traversal and tracking the horizontal distance of each node from the root.

#### Approach
Use level-order traversal with horizontal distance tracking. Only add the first node you see at each distance to the map. Steps: 1. Use level order traversal with horizontal distance tracking. 2. Key implementation details: a. Use TreeMap to maintain nodes sorted by horizontal distance. b. Use Queue with Pair(node, distance) for level traversal. c. Only insert into map if distance not seen before. 3. Algorithm steps: a. Initialize TreeMap (distance → first node value) and Queue. b. For each node in level order: If distance not in map, add node value. Process left child with distance-1. Process right child with distance+1. c. Return map values in order. 4. Example with tree [1,2,3,4,5,6,7]: Root 1 at d=0: map={0:1}. Level 1: 2(d=-1), 3(d=1): map={-1:2, 0:1, 1:3}. Level 2: try 4(d=-2), 5(d=0), 6(d=0), 7(d=2). Final map: {-2:4, -1:2, 0:1, 1:3, 2:7}. 5. Time Complexity: O(N log W) where W is width of tree. 6. Space Complexity: O(W) for queue and map. 7. First node at each distance remains in map.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public List<Integer> topView(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Map<Integer, Integer> map = new TreeMap<>();
    Queue<Pair> queue = new LinkedList<>();
    queue.offer(new Pair(root, 0));
    while (!queue.isEmpty()) {
        Pair pair = queue.poll();
        TreeNode node = pair.node;
        int hd = pair.horizontalDistance;
        if (!map.containsKey(hd)) {
            map.put(hd, node.data);
        }
        if (node.left != null) {
            queue.offer(new Pair(node.left, hd - 1));
        }
        if (node.right != null) {
            queue.offer(new Pair(node.right, hd + 1));
        }
    }
    for (int val : map.values()) {
        result.add(val);
    }
    return result;
}
```

## Relationship and Structure Operations

### Lowest Common Ancestor
#### Description
Find the lowest common ancestor (LCA) of two nodes in a binary tree. The LCA is the deepest node that has both nodes as descendants. It's like finding the common ancestor in a family tree. For example, in a tree with root 3, left child 5, and right child 1, the LCA of nodes 5 and 1 would be node 3. If one node is a descendant of the other, that node itself is the LCA. The function should efficiently traverse the tree once to find both nodes and identify their common ancestor.

#### Approach
If both nodes are found in different subtrees of a node, that node is the LCA. If both are in the same subtree, continue searching there. Steps: 1. Use a recursive DFS approach to find both nodes and their common ancestor simultaneously. 2. The key insight is that for any node: a. If it's null or equals either p or q, return the node itself. b. If both left and right subtrees return non-null, current node is the LCA. c. If one subtree returns null, return the non-null result from other subtree. 3. Algorithm steps: a. Base case: if current node is null or equals p or q, return current node. b. Recursively search in left and right subtrees. c. If both recursive calls return non-null, current node is LCA. d. Otherwise, return the non-null value (or null if both are null). 4. Example with tree [3,5,1]: Start at root 3: search left for 5, right for 1. Left subtree finds 5, right subtree finds 1. Both are non-null, so 3 is the LCA. 5. Time Complexity: O(N) where N is number of nodes. 6. Space Complexity: O(H) where H is tree height.

#### Default Input
```
root.data = 3
root.left.data = 5
root.right.data = 1
p = 5
q = 1
```

#### Code
```java
public int lowestCommonAncestor(BinaryTreeResponse.TreeNodeDTO rootDto, int p, int q) {
    TreeNode root = fromDTO(rootDto);
    TreeNode result = lcaHelper(root, p, q);
    return result != null ? result.data : -1;
}

private TreeNode lcaHelper(TreeNode node, int p, int q) {
    if (node == null || node.data == p || node.data == q) {
        return node;
    }
    
    TreeNode left = lcaHelper(node.left, p, q);
    TreeNode right = lcaHelper(node.right, p, q);
    
    if (left != null && right != null) {
        return node;
    }
    
    return left != null ? left : right;
}

private TreeNode fromDTO(BinaryTreeResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Nodes at Distance K
#### Description
Find all nodes exactly K distance away from a target node. The distance is the number of edges on the shortest path. It's like finding all people exactly K steps away from someone in a network. For example, in a tree with root 3, left child 5, and right child 1, if the target is node 5 and K=1, the result would be [3] (only the parent of 5 is at distance 1). If K=2 and the target is still 5, the result would be [1] (the sibling subtree node). The challenge is to handle nodes that are K distance away by going up through parent nodes, which requires building a parent mapping.

#### Approach
Build a parent map first, then use BFS from the target to explore in all three directions: left, right, and up (via parent). Steps: 1. Use combination of DFS and BFS with parent tracking. 2. Key implementation details: a. Build parent map using DFS to enable upward traversal. b. Find target node in tree. c. Use BFS from target to find nodes at distance K. d. Track visited nodes to avoid cycles. 3. Algorithm steps: a. Create parent mapping for all nodes. b. Locate target node using DFS. c. Start BFS from target: Track distance from target. Explore in all three directions: Left child, Right child, Parent (using parent map). When distance=K, add nodes to result. 4. Example with tree [3,5,1,6,2,0,8] target=5 K=2: Build parent map: 5→3, 6→5, 2→5, 1→3, etc. Start BFS from 5: Distance 1: nodes 3,6,2. Distance 2: nodes 1,7 (result). 5. Time Complexity: O(N) for parent map + O(N) for BFS. 6. Space Complexity: O(N) for parent map and queue. 7. Handle edge cases: target not found, K=0, empty tree.

#### Default Input
```
root.data = 3
root.left.data = 5
root.right.data = 1
target = 5
k = 1
```

#### Code
```java
public List<Integer> distanceK(BinaryTreeResponse.TreeNodeDTO rootDto, int target, int k) {
    TreeNode root = fromDTO(rootDto);
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Map<TreeNode, TreeNode> parentMap = new HashMap<>();
    buildParentMap(root, parentMap);
    TreeNode targetNode = findTargetNode(root, target);
    if (targetNode == null) return result;
    Set<TreeNode> visited = new HashSet<>();
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(targetNode);
    visited.add(targetNode);
    int distance = 0;
    while (!queue.isEmpty() && distance <= k) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (distance == k) {
                result.add(node.data);
            }
            if (node.left != null && !visited.contains(node.left)) {
                queue.offer(node.left);
                visited.add(node.left);
            }
            if (node.right != null && !visited.contains(node.right)) {
                queue.offer(node.right);
                visited.add(node.right);
            }
            TreeNode parent = parentMap.get(node);
            if (parent != null && !visited.contains(parent)) {
                queue.offer(parent);
                visited.add(parent);
            }
        }
        distance++;
    }
    return result;
}
```

### Serialize Binary Tree
#### Description
Convert a binary tree into a string that can be converted back to the same tree. It's like saving a tree structure to a file. Serialization converts the tree into a format that can be easily stored or transmitted. For example, a tree with root 1, left child 2, and right child 3 might be serialized as "1,2,3,null,null,null,null". The implementation should handle all possible tree structures, including empty trees, and ensure no information is lost during the serialization process.

#### Approach
Use level-order traversal and include null values so you can reconstruct the exact structure. Steps: 1. Use level-order traversal with null marker representation. 2. Key implementation details: a. Use StringBuilder for efficient string construction. b. Include null children in serialization. c. Use queue for level-order traversal. d. Remove trailing nulls for efficiency. 3. Algorithm steps: a. Handle empty tree case separately. b. Initialize queue with root and StringBuilder. c. For each node in level order: Append node value or 'null' to string. Add both children to queue (even if null). d. Clean up trailing nulls and commas. 4. Example with tree [1,2,3,null,null,4,5]: Process 1: sb='1,'. Process 2,3: sb='1,2,3,'. Process null,null,4,5: sb='1,2,3,null,null,4,5'. Clean trailing: no change needed. 5. Time Complexity: O(N) for traversal. 6. Space Complexity: O(W) for queue, O(N) for string. 7. Format should be consistent for deserialization.

#### Default Input
```
root.data = 1
root.left.data = 2
root.right.data = 3
```

#### Code
```java
public String serialize(BinaryTreeResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    if (root == null) return "null";
    StringBuilder sb = new StringBuilder();
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    while (!queue.isEmpty()) {
        TreeNode node = queue.poll();
        if (node == null) {
            sb.append("null,");
        } else {
            sb.append(node.data).append(",");
            queue.offer(node.left);
            queue.offer(node.right);
        }
    }
    String result = sb.toString();
    while (result.endsWith("null,")) {
        result = result.substring(0, result.length() - 5);
    }
    if (result.endsWith(",")) {
        result = result.substring(0, result.length() - 1);
    }
    return result;
}
```

### Deserialize Binary Tree
#### Description
Convert a serialized string back into a binary tree. This is the reverse of serialization - like reading a saved file and rebuilding the tree. For example, given the serialized string "1,2,3,null,null,4,5", the function should reconstruct a tree with root 1, left child 2, and right child 3 (with left child 4 and right child 5). The deserialization process must correctly interpret null values to reconstruct the exact structure of the original tree, preserving both the topology and node values.

#### Approach
Use level-order reconstruction. Process values in pairs (left and right children) and use a queue to track which nodes need children. Steps: 1. Use level-order reconstruction with queue. 2. Key implementation details: a. Parse input string into array of values. b. Use queue to track nodes needing children. c. Handle null values explicitly. d. Process two values at a time (left and right child). 3. Algorithm steps: a. Handle empty/null input cases. b. Create root from first value. c. Add root to queue. d. Process remaining values in pairs: Poll node from queue. Create left child if value isn't 'null'. Create right child if value isn't 'null'. Add non-null children to queue. 4. Example with "1,2,3,null,null,4,5": Create root(1): queue=[1]. Process 2,3: root.left=2, root.right=3, queue=[2,3]. Process null,null: 2.left=null, 2.right=null, queue=[3]. Process 4,5: 3.left=4, 3.right=5. 5. Time Complexity: O(N) where N is number of nodes. 6. Space Complexity: O(W) for queue (W is max width). 7. Handle edge cases: malformed input, trailing values.

#### Default Input
```
data = 1,2,3,null,null,4,5
```

#### Code
```java
public BinaryTreeResponse.TreeNodeDTO deserialize(String data) {
    if (data.equals("null") || data.isEmpty()) return null;
    String[] values = data.split(",");
    if (values.length == 0) return null;
    TreeNode root = new TreeNode(Integer.parseInt(values[0]));
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    int i = 1;
    while (!queue.isEmpty() && i < values.length) {
        TreeNode node = queue.poll();
        if (!values[i].equals("null")) {
            node.left = new TreeNode(Integer.parseInt(values[i]));
            queue.offer(node.left);
        }
        i++;
        if (i >= values.length) break;
        if (!values[i].equals("null")) {
            node.right = new TreeNode(Integer.parseInt(values[i]));
            queue.offer(node.right);
        }
        i++;
    }
    return toDTO(root);
}
```

