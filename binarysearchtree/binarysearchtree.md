# BST Developer Handbook (Mindmap Structured)

## BST Construction & Traversal

### BST from Preorder

#### Description
Build a Binary Search Tree from its preorder traversal. In preorder, you see the root first, then left subtree, then right subtree. It's like reconstructing a family tree from a list where parents come before their children. Given the preorder traversal of a BST, you need to reconstruct the original tree while maintaining the BST property (all nodes in left subtree < root < all nodes in right subtree). Example: For preorder [8, 5, 1, 7, 10, 12], the root is 8, with left subtree containing [5, 1, 7] and right subtree containing [10, 12]. The resulting BST would have 8 as root, with 5 as left child (having 1 and 7 as its children), and 10 as right child (having 12 as its right child).

#### Approach
The first element is always the root. Use bounds to decide where each element belongs - if it's too big for the current position, it doesn't belong there. Steps: 1. The approach uses the property that in a preorder traversal, the first element is always the root. 2. For each element in the preorder array, we determine if it should be added to the current subtree based on a bound value. 3. We use a helper function that takes the preorder array, an upper bound, and a mutable index. 4. If the current value exceeds the bound or we've used all elements, return null. 5. Otherwise, create a node with the current value, increment the index, and recursively build left and right subtrees. 6. For left children, the bound is the parent's value (since all left nodes must be smaller). 7. For right children, we use the parent's bound (ensuring right subtree values are less than ancestors). 8. The recursive process naturally builds the entire BST following BST properties.

#### Default Input
```
Property = Value
--- = ---
preorder = [8, 5, 1, 7, 10, 12]
```

#### Code
```java
public BSTResponse.TreeNodeDTO bstFromPreorder(List<Integer> preorder) {
    TreeNode root = bstFromPreorderHelper(preorder, Integer.MAX_VALUE, new int[]{0});
    return toDTO(root);
}

private TreeNode bstFromPreorderHelper(List<Integer> preorder, int bound, int[] index) {
    if (index[0] == preorder.size() || preorder.get(index[0]) > bound) return null;
    TreeNode root = new TreeNode(preorder.get(index[0]++));
    root.left = bstFromPreorderHelper(preorder, root.data, index);
    root.right = bstFromPreorderHelper(preorder, bound, index);
    return root;
}

private BSTResponse.TreeNodeDTO toDTO(TreeNode node) {
    if (node == null) return null;
    BSTResponse.TreeNodeDTO dto = new BSTResponse.TreeNodeDTO(node.data);
    dto.setLeft(toDTO(node.left));
    dto.setRight(toDTO(node.right));
    return dto;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### BST Iterator Inorder

#### Description
Build a BST from preorder traversal, then return its inorder traversal. This shows a key property of BSTs: inorder traversal always gives values in sorted order. It's like building a tree from a blueprint, then reading it in order. Example: For preorder input [8, 5, 1, 7, 10, 12], first construct the BST (root 8, with left subtree 5, 1, 7 and right subtree 10, 12), then return the inorder traversal [1, 5, 7, 8, 10, 12]. The calculation involves first building the tree according to BST rules, then traversing it in left-root-right order.

#### Approach
First build the tree from preorder, then do an inorder walk to get sorted values. Steps: 1. First, construct the BST from the given preorder traversal array using the bstFromPreorderHelper method. 2. This helper function follows the same approach as in the BST from Preorder problem, using bounds to determine where each node goes. 3. Create an empty result list to store the inorder traversal elements. 4. Perform an inorder traversal of the constructed BST using recursion: a. Recursively traverse the left subtree, b. Visit the current node and add its value to the result list, c. Recursively traverse the right subtree. 5. The inorder traversal of a BST naturally produces elements in ascending order, which is a key property of BSTs. 6. Return the final inorder traversal list with all elements sorted in ascending order.

#### Default Input
```
Property = Value
--- = ---
preorder = [8, 5, 1, 7, 10, 12]
```

#### Code
```java
public List<Integer> bstIteratorInorder(List<Integer> preorder) {
    TreeNode root = bstFromPreorderHelper(preorder, Integer.MAX_VALUE, new int[]{0});
    List<Integer> inorder = new java.util.ArrayList<>();
    inorderTraversal(root, inorder);
    return inorder;
}

private TreeNode bstFromPreorderHelper(List<Integer> preorder, int bound, int[] index) {
    if (index[0] == preorder.size() || preorder.get(index[0]) > bound) return null;
    TreeNode root = new TreeNode(preorder.get(index[0]++));
    root.left = bstFromPreorderHelper(preorder, root.data, index);
    root.right = bstFromPreorderHelper(preorder, bound, index);
    return root;
}

private void inorderTraversal(TreeNode node, List<Integer> res) {
    if (node == null) return;
    inorderTraversal(node.left, res);
    res.add(node.data);
    inorderTraversal(node.right, res);
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

## BST Modification

### Delete Node in BST

#### Description
Delete a node from a BST while keeping the tree valid. It's like removing a person from a family tree and reconnecting everyone properly. This operation requires careful handling of three cases: when the node has no children, one child, or two children. Example: In a BST [5, 3, 6], deleting the node with key 3 results in [5, null, 6]. For more complex cases like deleting a node with two children, you would replace the node with its inorder successor (smallest value in its right subtree). For instance, in a BST [10, 5, 15, 3, 7, null, 18], deleting 10 would replace it with 15, resulting in [15, 5, 18, 3, 7].

#### Approach
Handle three cases: no children (just remove), one child (replace with that child), or two children (replace with inorder successor). Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Search for the node with the given key by traversing the BST based on key comparison. 3. Once the target node is found, handle three possible cases: a. If the node has no left child, replace it with its right child. b. If the node has no right child, replace it with its left child. c. If the node has both children, find the leftmost node in the right subtree (inorder successor). 4. For case (c), connect the left subtree of the deleted node to the leftmost node of the right subtree. 5. Replace the deleted node with its right subtree, effectively removing it from the BST while maintaining the BST property. 6. Special handling for the root node: if the root is the node to be deleted, apply the connector function directly. 7. Convert the modified BST back to DTO representation and return it. 8. This approach maintains the BST property where all left children are smaller and all right children are larger than their parent.

#### Default Input
```
Property = Value
--- = ---
key = 3
root = _object_
```

#### Code
```java
public BSTResponse.TreeNodeDTO deleteNode(BSTResponse.TreeNodeDTO rootDto, int key) {
    TreeNode root = fromDTO(rootDto);
    TreeNode newRoot = deleteNodeInternal(root, key);
    return toDTO(newRoot);
}

private TreeNode deleteNodeInternal(TreeNode root, int key) {
    if (root == null) return null;
    if (root.data == key) {
        return connector(root);
    }
    TreeNode node = root;
    while (node != null) {
        if (node.data > key) {
            if (node.left != null && node.left.data == key) {
                node.left = connector(node.left);
                break;
            } else {
                node = node.left;
            }
        } else {
            if (node.right != null && node.right.data == key) {
                node.right = connector(node.right);
                break;
            } else {
                node = node.right;
            }
        }
    }
    return root;
}

private TreeNode connector(TreeNode root) {
    if (root.left == null) return root.right;
    if (root.right == null) return root.left;
    TreeNode leftChild = root.left;
    TreeNode leftmostChildInRightSubtree = root.right;
    while (leftmostChildInRightSubtree.left != null) {
        leftmostChildInRightSubtree = leftmostChildInRightSubtree.left;
    }
    leftmostChildInRightSubtree.left = leftChild;
    return root.right;
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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

### Insert into BST

#### Description
Insert a new value into a BST while keeping it valid. It's like adding a new person to a sorted family tree in the right spot. The BST property ensures that for any node, all values in its left subtree are smaller, and all values in its right subtree are larger. Example: In a BST [4, 2, 7], inserting value 5 would place it as the left child of 7, resulting in [4, 2, 7, null, null, 5]. The calculation involves traversing the tree to find the appropriate position: compare the new value with each node - if smaller, go left; if larger, go right; continue until finding a null spot where the new node belongs.

#### Approach
Walk down the tree comparing values - go left if smaller, right if larger. When you find an empty spot, insert there. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Handle the edge case: If the root is null, create a new node with the given value and return it. 3. Use an iterative approach to find the correct insertion position: a. Start from the root node. b. Compare the insertion value with the current node's value. c. If the insertion value is less than the current node's value: i. If the left child is null, create a new node and assign it as the left child. ii. Otherwise, move to the left child and continue the search. d. If the insertion value is greater than or equal to the current node's value: i. If the right child is null, create a new node and assign it as the right child. ii. Otherwise, move to the right child and continue the search. 4. The iterative process continues until we find a null position where we can insert the new node. 5. Convert the modified BST back to DTO representation and return it. 6. This approach maintains the BST property where all values in the left subtree are less than the node and all values in the right subtree are greater than or equal to the node.

#### Default Input
```
Property = Value
--- = ---
root = _object_
val = 5
```

#### Code
```java
public BSTResponse.TreeNodeDTO insertIntoBST(BSTResponse.TreeNodeDTO rootDto, int val) {
    TreeNode root = fromDTO(rootDto);
    TreeNode newRoot = insertIntoBSTInternal(root, val);
    return toDTO(newRoot);
}

private TreeNode insertIntoBSTInternal(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    TreeNode current = root;
    while (true) {
        if (val < current.data) {
            if (current.left == null) {
                current.left = new TreeNode(val);
                break;
            } else {
                current = current.left;
            }
        } else {
            if (current.right == null) {
                current.right = new TreeNode(val);
                break;
            } else {
                current = current.right;
            }
        }
    }
    return root;
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private BSTResponse.TreeNodeDTO toDTO(TreeNode node) {
    if (node == null) return null;
    BSTResponse.TreeNodeDTO dto = new BSTResponse.TreeNodeDTO(node.data);
    dto.setLeft(toDTO(node.left));
    dto.setRight(toDTO(node.right));
    return dto;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

## Validation & Structure Analysis

### Check if BST

#### Description
Check if a binary tree is a valid BST. A valid BST ensures that for every node, all values in its left subtree are strictly smaller than the node's value, and all values in its right subtree are strictly greater. It's like checking if a family tree follows age rules. Example: Tree [2, 1, 3] is a valid BST because 1 < 2 < 3. However, tree [5, 1, 4, null, null, 3, 6] is not a valid BST because 3 (in the right subtree of 5) is smaller than 5. The validation involves recursively checking each node against valid range constraints that narrow as you traverse the tree.

#### Approach
Use range constraints that get tighter as you go down. Each node must be within its allowed range, and that range narrows for its children. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use a recursive validation approach with range constraints: a. Initialize the valid range for the root node: (MIN_VALUE, MAX_VALUE). b. For each node, check if its value is within the valid range for that position. c. For the left subtree, update the upper bound to the current node's value (all left descendants must be less than the current node). d. For the right subtree, update the lower bound to the current node's value (all right descendants must be greater than the current node). e. If any node's value falls outside its valid range, return false. 3. Base case: null nodes are considered valid BSTs. 4. The recursive check ensures that every node in the tree follows the BST property: a. All values in the left subtree are strictly less than the node's value. b. All values in the right subtree are strictly greater than the node's value. c. Both left and right subtrees must also be valid BSTs. 5. Return true if all nodes satisfy their respective range constraints.

#### Default Input
```
Property = Value
--- = ---
root = _object_
```

#### Code
```java
public boolean isBST(BSTResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    return validateBST(root, Integer.MIN_VALUE, Integer.MAX_VALUE);
}

private boolean validateBST(TreeNode node, int min, int max) {
    if (node == null) return true;
    if (node.data <= min || node.data >= max) return false;
    return validateBST(node.left, min, node.data) && validateBST(node.right, node.data, max);
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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

### Largest BST Subtree

#### Description
Find the largest valid BST subtree in a binary tree. Not every binary tree is a valid BST, but it might contain subtrees that are valid BSTs. It's like finding the biggest valid section in a broken structure. Example: In a tree [10, 5, 15, 1, 8, null, 7], the entire tree is not a valid BST (because 7 in the right subtree is less than 10), but it contains valid BST subtrees. The largest valid BST subtree would be [5, 1, 8] with size 3. The calculation involves a post-order traversal with validation at each node to check if it forms a valid BST with its descendants.

#### Approach
Use post-order traversal to check each subtree from bottom up. For each node, check if it forms a valid BST with its children, and track the largest valid BST found. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use a post-order traversal approach (process left and right children before the current node). 3. Define a helper NodeValue class to track three values for each subtree: a. minNode: Minimum value in the subtree. b. maxNode: Maximum value in the subtree. c. maxSize: Size of the largest BST in the subtree. 4. For each node in the post-order traversal: a. Recursively process the left and right subtrees to get their NodeValues. b. Check if the current subtree forms a valid BST: i. The max value in the left subtree must be less than the current node. ii. The min value in the right subtree must be greater than the current node. iii. Both left and right subtrees must themselves be valid BSTs. c. If the subtree is a valid BST: i. Update minNode as the minimum of current node value and left subtree's minimum. ii. Update maxNode as the maximum of current node value and right subtree's maximum. iii. Update maxSize as the sum of left subtree size, right subtree size, and 1 (for the current node). d. If the subtree is not a valid BST: i. Set invalid min/max indicators (MIN_VALUE, MAX_VALUE). ii. maxSize is the maximum of left and right subtrees' maxSize. 5. Base case: A null node returns {MAX_VALUE, MIN_VALUE, 0} indicating an empty but valid BST. 6. Return the maxSize of the root, which represents the size of the largest BST in the tree. 7. This approach has O(n) time complexity as each node is processed once.

#### Default Input
```
Property = Value
--- = ---
root = _object_
```

#### Code
```java
public int largestBST(BSTResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    return largestBSTSubtreeHelper(root).maxSize;
}

private static class NodeValue {
    int minNode, maxNode, maxSize;
    NodeValue(int minNode, int maxNode, int maxSize) {
        this.minNode = minNode;
        this.maxNode = maxNode;
        this.maxSize = maxSize;
    }
}

private NodeValue largestBSTSubtreeHelper(TreeNode node) {
    if (node == null) {
        return new NodeValue(Integer.MAX_VALUE, Integer.MIN_VALUE, 0);
    }
    NodeValue left = largestBSTSubtreeHelper(node.left);
    NodeValue right = largestBSTSubtreeHelper(node.right);
    if (left.maxNode < node.data && node.data < right.minNode) {
        return new NodeValue(
            Math.min(node.data, left.minNode),
            Math.max(node.data, right.maxNode),
            left.maxSize + right.maxSize + 1
        );
    }
    return new NodeValue(Integer.MIN_VALUE, Integer.MAX_VALUE, Math.max(left.maxSize, right.maxSize));
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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

### Recover BST

#### Description
Fix a BST where two nodes were swapped by mistake. It's like fixing a sorted list where two items got swapped. The task is to swap these nodes back to their correct positions without changing the tree structure. Example: In a tree [1, 3, null, null, 2] (where 3 is the left child of 1, and 2 is the right child of 3), nodes 1 and 3 were swapped incorrectly. The correct BST should be [3, 1, null, null, 2]. The solution exploits the fact that an inorder traversal of a valid BST produces a sorted sequence; the swapped nodes will appear as anomalies in this sequence, which we can identify and correct.

#### Approach
Do an inorder traversal and look for places where the sorted order breaks - those are the swapped nodes. Then swap them back. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. The key insight is that an inorder traversal of a valid BST produces elements in sorted (ascending) order. 3. When two nodes are swapped, there will be anomalies in this sorted sequence. 4. Use an inorder traversal to identify the swapped nodes: a. Track four key nodes: first, middle, last, and previous. b. The previous node helps compare adjacent nodes during traversal. c. During inorder traversal, if current node's value is less than previous node's value (violation of BST property): i. If this is the first violation: mark previous node as first and current node as middle. ii. If this is the second violation: mark current node as last. 5. After traversal, there are two possible scenarios: a. If both first and last nodes are identified (two separate violations), swap their values. b. If only first and middle nodes are identified (adjacent nodes were swapped), swap their values. 6. Convert the corrected BST back to DTO representation and return it. 7. This approach has O(n) time complexity and O(h) space complexity (from the recursion stack), where h is the height of the BST.

#### Default Input
```
Property = Value
--- = ---
root = _object_
```

#### Code
```java
public BSTResponse.TreeNodeDTO recoverTree(BSTResponse.TreeNodeDTO rootDto) {
    TreeNode root = fromDTO(rootDto);
    TreeNode[] first = {null};
    TreeNode[] middle = {null};
    TreeNode[] last = {null};
    TreeNode[] prev = {null};
    inorderRecover(root, first, middle, last, prev);
    if (first[0] != null && last[0] != null) {
        int temp = first[0].data;
        first[0].data = last[0].data;
        last[0].data = temp;
    } else if (first[0] != null && middle[0] != null) {
        int temp = first[0].data;
        first[0].data = middle[0].data;
        middle[0].data = temp;
    }
    return toDTO(root);
}
```

## Specialized Search & Lookup

### Floor and Ceil of BST

#### Description
Find the floor and ceiling of a key in a BST. Floor is the largest value ≤ key, ceiling is the smallest value ≥ key. It's like finding the closest numbers above and below a target. Example: In a BST [8, 4, 12] with key = 10, the floor is 8 (largest value ≤ 10) and the ceiling is 12 (smallest value ≥ 10). If key = 5, the floor would be 4 and the ceiling would be 8. The calculation involves traversing the tree based on BST properties to efficiently find both values.

#### Approach
Do two separate traversals - one for floor, one for ceiling. For floor, go right when you find a smaller value. For ceiling, go left when you find a larger value. Steps: 1. The approach involves two separate traversals of the BST to find the floor and ceiling values. 2. For finding the floor (largest value ≤ key): a. Initialize floor as -1 (to handle case when no floor exists). b. Start from the root and traverse the tree. c. If the current node's value equals the key, that's the floor value. d. If current node's value is less than key, update floor and move right. e. If current node's value is greater than key, move left without updating floor. 3. For finding the ceil (smallest value ≥ key): a. Initialize ceil as -1 (to handle case when no ceil exists). b. Start from the root and traverse the tree again. c. If the current node's value equals the key, that's the ceil value. d. If current node's value is greater than key, update ceil and move left. e. If current node's value is less than key, move right without updating ceil. 4. Return both floor and ceil values as a list. 5. This approach leverages the BST property to efficiently find these values without visiting all nodes.

#### Default Input
```
Property = Value
--- = ---
key = 10
root = _object_
```

#### Code
```java
public List<Integer> floorCeilOfBST(BSTResponse.TreeNodeDTO rootDto, int key) {
    TreeNode root = fromDTO(rootDto);
    int floor = -1, ceil = -1;
    TreeNode current = root;
    while (current != null) {
        if (current.data == key) {
            floor = current.data;
            break;
        } else if (current.data < key) {
            floor = current.data;
            current = current.right;
        } else {
            current = current.left;
        }
    }
    current = root;
    while (current != null) {
        if (current.data == key) {
            ceil = current.data;
            break;
        } else if (current.data > key) {
            ceil = current.data;
            current = current.left;
        } else {
            current = current.right;
        }
    }
    return java.util.Arrays.asList(floor, ceil);
}
```

### Kth Smallest and Largest in BST

#### Description
Find the kth smallest and kth largest elements in a BST. The kth smallest is the kth element in sorted order, while the kth largest is the (n-k+1)th smallest. It's like finding the kth person in a sorted line from both ends. Example: In a BST [5, 3, 6] with k = 2, the inorder traversal gives [3, 5, 6]. The 2nd smallest element is 5, and the 2nd largest element is 5 as well (since there are only 3 nodes). If k = 1, we'd return [3, 6] (the smallest and largest elements). The solution leverages the fact that an inorder traversal of a BST produces values in ascending order.

#### Approach
Use inorder traversal for kth smallest (left-root-right), reverse inorder for kth largest (right-root-left). Count as you go and stop when you reach k. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use the property that the inorder traversal of a BST gives elements in ascending order. 3. For finding the kth smallest element: a. Perform an inorder traversal (left-root-right). b. Use a counter that decrements with each node visited. c. When the counter reaches zero, we've found the kth smallest element. d. Store this value in a result array and return early from that subtree. 4. For finding the kth largest element: a. Perform a reverse inorder traversal (right-root-left). b. Use a similar counter approach as for the kth smallest. c. When the counter reaches zero, we've found the kth largest element. d. Store this value in a result array and return early from that subtree. 5. Return both the kth smallest and kth largest values as a list. 6. This approach leverages the BST property to efficiently find these values without sorting or storing the entire traversal.

#### Default Input
```
Property = Value
--- = ---
k = 2
root = _object_
```

#### Code
```java
public List<Integer> kthSmallestLargest(BSTResponse.TreeNodeDTO rootDto, int k) {
    TreeNode root = fromDTO(rootDto);
    return java.util.Arrays.asList(kthSmallest(root, k), kthLargest(root, k));
}

private int kthSmallest(TreeNode root, int k) {
    int[] count = {k};
    int[] result = {-1};
    inorderKth(root, count, result);
    return result[0];
}

private void inorderKth(TreeNode node, int[] count, int[] result) {
    if (node == null) return;
    inorderKth(node.left, count, result);
    if (--count[0] == 0) {
        result[0] = node.data;
        return;
    }
    inorderKth(node.right, count, result);
}

private int kthLargest(TreeNode root, int k) {
    int[] count = {k};
    int[] result = {-1};
    reverseInorderKth(root, count, result);
    return result[0];
}

private void reverseInorderKth(TreeNode node, int[] count, int[] result) {
    if (node == null) return;
    reverseInorderKth(node.right, count, result);
    if (--count[0] == 0) {
        result[0] = node.data;
        return;
    }
    reverseInorderKth(node.left, count, result);
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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

### Search in BST

#### Description
Search for a value in a BST and return the subtree starting at that node. If not found, return null. It's like looking up a name in a phone book - you follow the sorted order. Example: In a BST [4, 2, 7, 1, 3], searching for value 2 would return the subtree [2, 1, 3]. Searching for 5 would return null. The search leverages the BST property to efficiently navigate the tree - if the search value is less than the current node, go left; if greater, go right; if equal, return the current subtree.

#### Approach
Walk down the tree comparing values - go left if smaller, right if larger. When you find a match, return that subtree. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use an iterative approach for searching in the BST: a. Start from the root node. b. While the current node is not null and its value doesn't match the search value: i. If the search value is less than the current node's value, move to the left child. ii. If the search value is greater than the current node's value, move to the right child. c. The loop continues until either the value is found or a null node is reached. 3. If the search value is found, return the subtree rooted at that node. 4. If the search value is not found (reached a null node), return null. 5. Convert the result back to DTO representation before returning. 6. This approach leverages the BST property where all left children are smaller and all right children are larger than their parent, allowing for efficient searching with O(h) time complexity, where h is the height of the tree.

#### Default Input
```
Property = Value
--- = ---
root = _object_
val = 2
```

#### Code
```java
public BSTResponse.TreeNodeDTO searchBST(BSTResponse.TreeNodeDTO rootDto, int val) {
    TreeNode root = fromDTO(rootDto);
    TreeNode result = searchBSTInternal(root, val);
    return toDTO(result);
}

private TreeNode searchBSTInternal(TreeNode root, int val) {
    while (root != null && root.data != val) {
        root = (root.data > val) ? root.left : root.right;
    }
    return root;
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
    if (dto == null) return null;
    TreeNode node = new TreeNode(dto.getData());
    node.left = fromDTO(dto.getLeft());
    node.right = fromDTO(dto.getRight());
    return node;
}

private BSTResponse.TreeNodeDTO toDTO(TreeNode node) {
    if (node == null) return null;
    BSTResponse.TreeNodeDTO dto = new BSTResponse.TreeNodeDTO(node.data);
    dto.setLeft(toDTO(node.left));
    dto.setRight(toDTO(node.right));
    return dto;
}

private static class TreeNode {
    int data;
    TreeNode left, right;
    TreeNode(int val) { data = val; }
}
```

### Successor and Predecessor in BST

#### Description
Find the predecessor and successor of a key in a BST. Predecessor is the largest value smaller than the key, successor is the smallest value larger than the key. It's like finding the numbers immediately before and after a target in a sorted list. Example: In a BST [8, 4, 12] with key = 10, the predecessor is 8 (largest value < 10) and the successor is 12 (smallest value > 10). If the key exists in the BST, its predecessor is the maximum value in its left subtree, and its successor is the minimum value in its right subtree. The calculation involves a specialized tree traversal to efficiently find both values.

#### Approach
Traverse the tree, updating predecessor when you see smaller values, successor when you see larger values. If you find the key itself, get predecessor from left subtree's max and successor from right subtree's min. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Initialize predecessor as -1 and successor as MAX_VALUE (to handle cases where they don't exist). 3. Use a recursive approach to traverse the BST: a. If the current node is null, return. b. If the current node's value is less than the key: i. Update the predecessor to the maximum of current predecessor and node's value. ii. Recursively search in the right subtree (as we need to find the largest value smaller than key). c. If the current node's value is greater than the key: i. Update the successor to the minimum of current successor and node's value. ii. Recursively search in the left subtree (as we need to find the smallest value larger than key). d. If the current node's value equals the key, we have special handling: i. For predecessor: Find the rightmost node in the left subtree. ii. For successor: Find the leftmost node in the right subtree. 4. After the traversal, check if successor equals MAX_VALUE and convert it to -1 if true. 5. Return both predecessor and successor as a list. 6. This approach efficiently finds both values in a single traversal of the BST, with worst-case time complexity O(h), where h is the height of the tree.

#### Default Input
```
Property = Value
--- = ---
key = 10
root = _object_
```

#### Code
```java
public List<Integer> succPredBST(BSTResponse.TreeNodeDTO rootDto, int key) {
    TreeNode root = fromDTO(rootDto);
    int[] predecessor = {-1};
    int[] successor = {Integer.MAX_VALUE};
    traverseSuccPred(root, key, predecessor, successor);
    return java.util.Arrays.asList(
        predecessor[0] == -1 ? -1 : predecessor[0], 
        successor[0] == Integer.MAX_VALUE ? -1 : successor[0]
    );
}

private void traverseSuccPred(TreeNode node, int key, int[] predecessor, int[] successor) {
    if (node == null) return;
    
    if (node.data < key) {
        predecessor[0] = Math.max(predecessor[0], node.data);
        traverseSuccPred(node.right, key, predecessor, successor);
    } else if (node.data > key) {
        successor[0] = Math.min(successor[0], node.data);
        traverseSuccPred(node.left, key, predecessor, successor);
    } else {
        if (node.left != null) {
            TreeNode temp = node.left;
            while (temp.right != null) {
                temp = temp.right;
            }
            predecessor[0] = temp.data;
        }
        
        if (node.right != null) {
            TreeNode temp = node.right;
            while (temp.left != null) {
                temp = temp.left;
            }
            successor[0] = temp.data;
        }
    }
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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

### Two Sum in BST

#### Description
Check if two elements in a BST sum to a target value k. It's like the two sum problem but on a tree. Example: In a BST [5, 3, 6] with target k = 9, the answer is true because 3 + 6 = 9. For k = 10, the answer would be false as no pair of nodes in this tree sums to 10. The solution efficiently uses the BST property and a two-pointer technique to check pairs without needing to store all possible combinations, essentially simulating an inorder traversal (which yields sorted values) and checking pairs from both ends.

#### Approach
Use two pointers - one moving from smallest to largest (inorder), one from largest to smallest (reverse inorder). Compare their sum with target and adjust pointers accordingly. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use a two-pointer technique with specialized iterators for BST traversal: a. Create two stacks: one for traversing the tree in ascending order (inorder) and one for traversing in descending order (reverse inorder). b. Initialize the stacks by pushing all leftmost nodes for the inorder stack and all rightmost nodes for the reverse inorder stack. 3. Use helper methods to get the next smallest element (from leftStack) and the next largest element (from rightStack). 4. Simulate two pointers moving from opposite ends of the sorted array: a. Get one node from each stack to have the current smallest and largest values. b. While the smallest value is less than the largest value (to avoid using the same node twice): i. Calculate the sum of their values. ii. If the sum equals the target, return true. iii. If the sum is less than the target, move to the next larger element in the ascending order. iv. If the sum is greater than the target, move to the next smaller element in the descending order. 5. Return false if no such pair is found. 6. This approach is efficient with O(n) time complexity and O(h) space complexity, where h is the height of the BST.

#### Default Input
```
Property = Value
--- = ---
k = 9
root = _object_
```

#### Code
```java
public boolean twoSumBST(BSTResponse.TreeNodeDTO rootDto, int k) {
    TreeNode root = fromDTO(rootDto);
    if (root == null) return false;
    java.util.Stack<TreeNode> leftStack = new java.util.Stack<>();
    java.util.Stack<TreeNode> rightStack = new java.util.Stack<>();
    pushAllLeft(root, leftStack);
    pushAllRight(root, rightStack);
    TreeNode left = getNextLeft(leftStack);
    TreeNode right = getNextRight(rightStack);
    while (left != null && right != null && left.data < right.data) {
        int sum = left.data + right.data;
        if (sum == k) return true;
        else if (sum < k) left = getNextLeft(leftStack);
        else right = getNextRight(rightStack);
    }
    return false;
}
```

### Lowest Common Ancestor in BST

#### Description
Find the Lowest Common Ancestor (LCA) of two nodes in a BST. The LCA is the deepest node that's an ancestor of both. It's like finding the common ancestor in a family tree. Example: In a BST [6, 2, 8, 0, 4, 7, 9, null, null, 3, 5] with nodes p = 2 and q = 8, the LCA is node 6 because it's the lowest node from which both 2 and 8 can be reached. For p = 2 and q = 4, the LCA would be node 2, as 2 is an ancestor of 4. In a BST, the LCA can be found efficiently by comparing node values with p and q, taking advantage of the BST property that all left descendants < node value < all right descendants.

#### Approach
If both nodes are on the same side of the current node, go that direction. If they're on different sides, the current node is the LCA. Steps: 1. Convert the input DTO to an internal TreeNode representation. 2. Use a recursive approach to find the lowest common ancestor (LCA): a. Base case: If the current node is null or matches either p or q, return the current node. b. Recursively search for p and q in the left subtree. c. Recursively search for p and q in the right subtree. d. If both left and right recursive calls return non-null values, it means p and q are in different subtrees, so the current node is the LCA. e. If only one of the recursive calls returns non-null, return that result up the recursion tree. 3. Note: This implementation actually uses the general binary tree LCA algorithm, but could be optimized for BSTs by using the property that p and q's positions relative to a node can be determined by value comparison. 4. A BST-specific optimization would check if both p and q are less than the current node (search left subtree), greater than the current node (search right subtree), or on different sides (current node is LCA). 5. The function returns the value of the LCA node or -1 if no LCA is found. 6. The time complexity is O(h) where h is the height of the BST.

#### Default Input
```
Property = Value
--- = ---
p = 2
q = 8
root = _object_
```

#### Code
```java
public int lca(BSTResponse.TreeNodeDTO rootDto, int p, int q) {
    TreeNode root = fromDTO(rootDto);
    TreeNode result = lcaInternal(root, p, q);
    return result != null ? result.data : -1;
}

private TreeNode lcaInternal(TreeNode root, int p, int q) {
    if (root == null || root.data == p || root.data == q) {
        return root;
    }
    
    TreeNode left = lcaInternal(root.left, p, q);
    TreeNode right = lcaInternal(root.right, p, q);
    
    if (left != null && right != null) {
        return root;
    }
    
    return left != null ? left : right;
}

private TreeNode fromDTO(BSTResponse.TreeNodeDTO dto) {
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
