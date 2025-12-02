# Graph Algorithms Developer Handbook

## I. Graph Traversal Algorithms

### DFS of Graph
#### Description
Perform a Depth First Search (DFS) traversal of a graph. DFS goes deep into one path before backtracking - like exploring a maze by going as far as you can before turning back. For example, with V=5 vertices and edges given by adj=[[1,2],[0,3,4],[0,4],[1],[1,2]], if we start DFS from vertex 0: We first visit 0, then explore path 0→1→3, backtrack to 1, explore 1→4, backtrack to 0, and finally explore 0→2. This gives us the DFS traversal order [0,1,3,4,2]. DFS explores as far as possible along each branch before backtracking, making it useful for tasks like finding paths, cycles, or connected components in a graph.

#### Approach
Start from a node, mark it visited, then recursively explore all unvisited neighbors. Steps: 1. Depth-First Search (DFS) is a fundamental graph traversal algorithm that explores as far as possible along each branch before backtracking. 2. The key idea is to start from a source node, visit it, mark it as visited, and then recursively visit all its unvisited adjacent nodes. 3. The implementation uses: a. A boolean array 'vis' to keep track of visited nodes and prevent cycles. b. A list 'ans' to store the traversal order. c. A recursive helper function that explores each node and its neighbors. 4. For disconnected graphs, we need to ensure all nodes are visited, which is why we have an outer loop that iterates through all vertices. 5. Algorithm steps: a. Initialize a boolean visited array of size V (number of vertices) with all values set to false. b. Initialize an empty list to store the traversal result. c. For each vertex i from 0 to V-1: i. If vertex i is not visited, call the DFS function starting from vertex i. d. In the DFS function: i. Mark the current node as visited. ii. Add the current node to the result list. iii. For each adjacent node of the current node: If the adjacent node is not visited, recursively call DFS for that node. 6. Example with V = 5, adj = [[1,2],[0,3,4],[0,4],[1],[1,2]]: Start DFS from node 0: Visit 0, then recursively visit 1, which leads to visiting 3, then 4, then backtrack to 1, then backtrack to 0, then visit 2. Result: [0, 1, 3, 4, 2]. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 8. Space Complexity: O(V) for the visited array and the recursion stack.

#### Default Input
```
V = 5
adj = [[1, 2], [0, 3, 4], [0, 4], [1], [1, 2]]
```

#### Code
```java
public List<Integer> dfsOfGraph(int V, List<List<Integer>> adj) {
    boolean[] vis = new boolean[V];
    List<Integer> ans = new ArrayList<>();
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            dfs(i, adj, vis, ans);
        }
    }
    return ans;
}

private void dfs(int node, List<List<Integer>> adj, boolean[] vis, List<Integer> ans) {
    vis[node] = true;
    ans.add(node);
    
    for (int it : adj.get(node)) {
        if (!vis[it]) {
            dfs(it, adj, vis, ans);
        }
    }
}
```

### BFS of Graph
#### Description
Perform a Breadth First Search (BFS) traversal of a graph. BFS visits all neighbors at the current level before moving to the next level - like ripples spreading from a stone dropped in water. For example, with V=5 vertices and edges given by adj=[[1,2],[0,3,4],[0,4],[1],[1,2]], if we start BFS from vertex 0: We first visit 0, then all its direct neighbors 1 and 2 (depth 1), then all unvisited neighbors of these vertices 3 and 4 (depth 2). This gives us the BFS traversal order [0,1,2,3,4]. BFS explores vertices level by level, making it useful for finding shortest paths or minimum steps in unweighted graphs.

#### Approach
Use a queue to explore nodes level by level. Visit all neighbors of current node before moving to next level. Steps: 1. Breadth-First Search (BFS) is a graph traversal algorithm that explores all vertices at the current depth level before moving on to vertices at the next depth level. 2. Unlike DFS which uses recursion to explore deeply, BFS uses a queue data structure to explore nodes level by level. 3. The implementation uses: a. A boolean array 'vis' to track visited nodes and prevent revisiting. b. A queue to maintain the order of exploration (FIFO). c. A list 'ans' to store the traversal order. 4. For disconnected graphs, we need an outer loop to ensure all components are explored. 5. Algorithm steps: a. Initialize a boolean visited array of size V (number of vertices) with all values set to false. b. Initialize an empty list to store the traversal result. c. For each vertex i from 0 to V-1: i. If vertex i is not visited, mark it as visited and call the BFS function starting from vertex i. d. In the BFS function: i. Create a queue and add the starting node to it. ii. While the queue is not empty: Dequeue a node (call it 'current'). Add 'current' to the result list. For each adjacent node of 'current': If the adjacent node is not visited, mark it as visited and enqueue it. 6. Example with V = 5, adj = [[1,2],[0,3,4],[0,4],[1],[1,2]]: Start BFS from node 0: Visit 0, enqueue 1 and 2, dequeue 1 and visit, enqueue 3 and 4, and so on. Result: [0, 1, 2, 3, 4]. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 8. Space Complexity: O(V) for the visited array and the queue.

#### Default Input
```
V = 5
adj = [[1, 2], [0, 3, 4], [0, 4], [1], [1, 2]]
```

#### Code
```java
public List<Integer> bfsOfGraph(int V, List<List<Integer>> adj) {
    boolean[] vis = new boolean[V];
    List<Integer> ans = new ArrayList<>();
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            vis[i] = true;
            bfs(i, adj, vis, ans);
        }
    }
    return ans;
}

private void bfs(int node, List<List<Integer>> adj, boolean[] vis, List<Integer> ans) {
    Queue<Integer> q = new LinkedList<>();
    q.add(node);
    
    while (!q.isEmpty()) {
        int current = q.poll();
        ans.add(current);
        
        for (int it : adj.get(current)) {
            if (!vis[it]) {
                vis[it] = true;
                q.add(it);
            }
        }
    }
}
```

### Detect Cycle in Directed Graph (DFS)
#### Description
Check if a directed graph has cycles - paths that loop back to the same vertex. It's like checking if you can get stuck in a loop. For example, in a graph with V=4 vertices and edges [[1],[2],[3],[1]], there is a cycle: 1→2→3→1. Similarly, a simple graph with edges [[1],[2],[3],[3]] doesn't have a cycle as no path leads back to its starting point. The solution uses DFS with two visited arrays: one for tracking all visited nodes and another for tracking nodes in the current DFS path. A cycle exists if we encounter a vertex that's already in our current DFS path.

#### Approach
Use two arrays: one for all visited nodes, one for nodes in current path. If we see a node already in current path, there's a cycle. Steps: 1. Detecting cycles in a directed graph requires tracking both visited nodes and nodes in the current DFS recursion stack. 2. The implementation uses two boolean arrays: a. 'vis' to mark nodes that have been visited in any path. b. 'dfsVis' to mark nodes that are part of the current DFS traversal path. 3. A cycle is detected when we encounter a node that is already in the current DFS path (marked in dfsVis). 4. Algorithm steps: a. Maintain two arrays: visited[] and dfsVisited[] (both initialized to false). b. For each unvisited vertex, call the DFS helper function. c. In the DFS helper function: i. Mark the current node as visited in both arrays. ii. Explore all adjacent nodes of the current node: If an adjacent node is not visited, recursively call DFS on it. If an adjacent node is already in the current DFS path (dfsVisited[it] is true), a cycle is detected. iii. When returning from a node, unmark it in the dfsVisited array (backtracking). 5. Example with V = 4, adj = [[1],[2],[3],[1]]: Start DFS from node 0: Mark vis[0]=true, dfsVis[0]=true. Visit node 1: Mark vis[1]=true, dfsVis[1]=true. Visit node 2: Mark vis[2]=true, dfsVis[2]=true. Visit node 3: Mark vis[3]=true, dfsVis[3]=true. Visit node 1: Already in dfsVis, cycle detected! 6. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 7. Space Complexity: O(V) for the visited arrays and the recursion stack.

#### Default Input
```
V = 4
adj = [[1], [2], [3], [1]]
```

#### Code
```java
public boolean isCyclicDFS(int V, List<Integer>[] adj) {
    boolean[] vis = new boolean[V];
    boolean[] dfsVis = new boolean[V];
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            if (isCyclicDFSHelper(i, adj, vis, dfsVis)) {
                return true;
            }
        }
    }
    return false;
}

private boolean isCyclicDFSHelper(int node, List<Integer>[] adj, boolean[] vis, boolean[] dfsVis) {
    vis[node] = true;
    dfsVis[node] = true;
    
    for (int it : adj[node]) {
        if (!vis[it]) {
            if (isCyclicDFSHelper(it, adj, vis, dfsVis)) {
                return true;
            }
        } else if (dfsVis[it]) {
            return true;
        }
    }
    dfsVis[node] = false;
    return false;
}
```

### Detect Cycle in Directed Graph (BFS/Kahn's Algorithm)
#### Description
Detect cycles in a directed graph using Kahn's Algorithm (BFS-based). The idea: if we can't process all nodes (some always have incoming edges), there's a cycle. For example, in a graph with V=4 vertices and edges [[1],[2],[3],[1]], there is a cycle: 1→2→3→1. The method uses the insight that a topological sort is only possible for acyclic graphs. It counts in-degrees of all vertices and tries to find a valid ordering by repeatedly processing nodes with 0 in-degree. If we can't process all vertices (some vertices still have non-zero in-degree at the end), then there must be a cycle in the graph.

#### Approach
Count in-degrees. Process nodes with 0 in-degree. If we can't process all nodes, there's a cycle. Steps: 1. This approach uses Kahn's algorithm, which is used for topological sorting of a directed acyclic graph (DAG). 2. The key insight is that if a directed graph has a cycle, we cannot produce a valid topological ordering of all vertices. 3. The algorithm works as follows: a. Calculate in-degree (number of incoming edges) for each vertex. b. Enqueue all vertices with in-degree 0 (these are the starting points with no dependencies). c. While the queue is not empty: i. Dequeue a vertex and add it to the result. ii. For each adjacent vertex, reduce its in-degree by 1. iii. If any adjacent vertex's in-degree becomes 0, enqueue it. d. If we can't visit all vertices (count != V), there must be a cycle in the graph. 4. The cycle detection logic uses the fact that in a DAG, Kahn's algorithm will eventually visit all vertices. 5. If there's a cycle, some vertices will never have their in-degree reduced to 0, and thus will never be processed. 6. Example with V = 4, adj = [[1],[2],[3],[1]]: Calculate in-degrees: [0,2,1,1]. Start with node 0 (in-degree 0). Process node 0, reduce in-degree of node 1 to 1. No more nodes with in-degree 0, algorithm terminates. Only 1 node visited out of 4, so there's a cycle. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 8. Space Complexity: O(V) for the queue and in-degree array.

#### Default Input
```
V = 4
adj = [[1], [2], [3], [1]]
```

#### Code
```java
public boolean isCyclicBFS(int V, List<Integer>[] adj) {
    int[] inDegree = new int[V];
    for (int i = 0; i < V; i++) {
        for (int it : adj[i]) {
            inDegree[it]++;
        }
    }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < V; i++) {
        if (inDegree[i] == 0) {
            q.add(i);
        }
    }
    int count = 0;
    while (!q.isEmpty()) {
        int node = q.poll();
        count++;
        for (int it : adj[node]) {
            inDegree[it]--;
            if (inDegree[it] == 0) {
                q.add(it);
            }
        }
    }
    return count != V;
}
```

### Check if Graph is Bipartite (DFS)
#### Description
Check if a graph is bipartite - can we color it with two colors so no adjacent vertices share the same color? It's like dividing people into two teams where no teammates are enemies. For example, a graph with V=4 vertices and edges [[1,3],[0,2],[1,3],[0,2]] is bipartite because we can color vertices {0,2} with one color and {1,3} with another color, and no edge connects vertices of the same color. However, a triangle graph with edges [[1,2],[0,2],[0,1]] is not bipartite as it's impossible to divide its vertices into two groups without having some adjacent vertices in the same group. The solution uses DFS with two colors to try to create a valid coloring.

#### Approach
Color vertices with two colors using DFS. If adjacent vertices get the same color, it's not bipartite. Steps: 1. A graph is bipartite if its vertices can be divided into two distinct sets such that no two adjacent vertices belong to the same set (or equivalently, the graph can be colored using only two colors where no adjacent nodes have the same color). 2. The solution uses Depth-First Search (DFS) with a coloring approach to determine if a graph is bipartite. 3. Implementation details: a. Use an array 'color[]' to store colors (0 or 1) for each vertex. -1 represents an uncolored vertex. b. For each uncolored vertex, try to color it and recursively color all adjacent vertices with the opposite color. c. If at any point an adjacent vertex already has the same color as the current vertex, the graph cannot be bipartite. 4. Algorithm steps: a. Initialize color[] with -1 for all vertices (indicating no color assigned). b. For each uncolored vertex, assign it color 0 and start DFS. c. In the DFS function: i. For each adjacent vertex: If it's not colored, assign the opposite color (1-col) and recursively call DFS. If it's already colored with the same color as the current vertex, return false (not bipartite). d. If no conflicts are found after processing all vertices, return true. 5. Example with V = 4, adj = [[1,3],[0,2],[1,3],[0,2]]: Start with node 0, color it 0. Assign color 1 to its neighbors (1 and 3). Continue with node 1, which leads to coloring node 2 with color 0. The pattern continues without conflicts, so the graph is bipartite. 6. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 7. Space Complexity: O(V) for the color array and recursion stack.

#### Default Input
```
V = 4
adj = [[1, 3], [0, 2], [1, 3], [0, 2]]
```

#### Code
```java
public boolean isBipartiteDFS(int V, List<Integer>[] adj) {
    int[] color = new int[V];
    Arrays.fill(color, -1);
    for (int i = 0; i < V; i++) {
        if (color[i] == -1) {
            if (!isBipartiteDFSHelper(i, 0, adj, color)) {
                return false;
            }
        }
    }
    return true;
}

private boolean isBipartiteDFSHelper(int node, int col, List<Integer>[] adj, int[] color) {
    color[node] = col;
    
    for (int it : adj[node]) {
        if (color[it] == -1) {
            if (!isBipartiteDFSHelper(it, 1 - col, adj, color)) {
                return false;
            }
        } else if (color[it] == col) {
            return false;
        }
    }
    return true;
}
```

### Check if Graph is Bipartite (BFS)
#### Description
Check if a graph is bipartite using BFS. Same idea as DFS version but explores level by level. A graph is bipartite if its vertices can be divided into two independent sets such that every edge connects vertices between these sets. For example, with vertices V=4 and edges [[1,3],[0,2],[1,3],[0,2]], the graph is bipartite because we can color vertices {0,2} with one color and {1,3} with another color, ensuring no two adjacent vertices have the same color. However, a triangle graph with edges [[0,1],[1,2],[2,0]] is not bipartite as it's impossible to divide its vertices into two sets without having adjacent vertices in the same set.

#### Approach
Use BFS to color vertices level by level. Color neighbors with opposite color. If conflict found, not bipartite. Steps: 1. A graph is bipartite if its vertices can be divided into two distinct sets such that no two adjacent vertices belong to the same set (or can be colored with two colors where no adjacent nodes have the same color). 2. This solution uses Breadth-First Search (BFS) with a level-by-level coloring approach to check if a graph is bipartite. 3. Implementation details: a. Use an array 'color[]' to store colors (0 or 1) for each vertex. -1 represents an uncolored vertex. b. Use a queue to perform BFS traversal. c. For each unvisited vertex, assign it a color and enqueue it. d. For each vertex in the queue, color all its uncolored adjacent vertices with the opposite color and enqueue them. e. If any adjacent vertex already has the same color as the current vertex, the graph cannot be bipartite. 4. Algorithm steps: a. Initialize color[] with -1 for all vertices (indicating no color assigned). b. For each uncolored vertex, start a BFS traversal: i. Assign it color 0 and enqueue it. ii. Process the queue until empty: For each adjacent vertex of the current node: If uncolored, assign the opposite color and enqueue it. If already colored with the same color as current node, return false. 5. Example with V = 4, adj = [[1,3],[0,2],[1,3],[0,2]]: Start BFS from node 0, color it 0. Process node 0: Color its neighbors (1,3) with color 1. Process node 1: Color its neighbor 2 with color 0. Process node 3: No conflicts found. Process node 2: No conflicts found. The graph is bipartite as no adjacent nodes have the same color. 6. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 7. Space Complexity: O(V) for the color array and the queue.

#### Default Input
```
V = 4
adj = [[1, 3], [0, 2], [1, 3], [0, 2]]
```

#### Code
```java
public boolean isBipartiteBFS(int V, List<Integer>[] adj) {
    int[] color = new int[V];
    Arrays.fill(color, -1);
    for (int i = 0; i < V; i++) {
        if (color[i] == -1) {
            if (!isBipartiteBFSHelper(i, adj, color)) {
                return false;
            }
        }
    }
    return true;
}

private boolean isBipartiteBFSHelper(int start, List<Integer>[] adj, int[] color) {
    Queue<Integer> q = new LinkedList<>();
    q.add(start);
    color[start] = 0;
    
    while (!q.isEmpty()) {
        int node = q.poll();
        
        for (int it : adj[node]) {
            if (color[it] == -1) {
                color[it] = 1 - color[node];
                q.add(it);
            } else if (color[it] == color[node]) {
                return false;
            }
        }
    }
    return true;
}
```

### Topological Sort (DFS)
#### Description
Find a linear ordering of vertices in a DAG where dependencies come first. It's like scheduling tasks - finish prerequisites before dependent tasks. For example, with V=6 vertices and edges [[0,2],[0,3],[1,3],[1,4],[2,4],[3,5],[4,5]], a valid topological sort could be [0,1,2,3,4,5] or [1,0,2,3,4,5]. The sort ensures that each vertex appears after all vertices it depends on. This is useful in scheduling tasks with dependencies, where a task must be completed before its dependent tasks can begin.

#### Approach
Use DFS: process all neighbors first, then add current node to stack. Pop stack to get ordering. Steps: 1. Topological sorting is a linear ordering of vertices in a directed graph such that for every directed edge u→v, vertex u comes before v in the ordering. 2. Topological sorting is only possible for Directed Acyclic Graphs (DAGs). 3. The DFS-based approach uses the concept of finishing time in DFS traversal. A vertex is added to the result only after all its adjacent vertices are processed. 4. Implementation details: a. Use a boolean array 'vis' to mark visited nodes. b. Use a stack to store the vertices in topologically sorted order. c. For each unvisited vertex, perform DFS traversal. d. After visiting all adjacent vertices of a vertex, push it onto the stack. e. After all vertices are processed, pop elements from the stack to get the topological ordering. 5. Algorithm steps: a. Initialize a visited array and an empty stack. b. For each unvisited vertex, call the DFS helper function. c. In the DFS helper function: i. Mark the current node as visited. ii. Recursively call DFS for all its adjacent unvisited vertices. iii. After processing all adjacent vertices, push the current vertex onto the stack. d. After DFS is complete for all vertices, pop elements from the stack to get the topological ordering. 6. Example with V = 6, adj = [[2,3],[3,4],[4],[5],[5],[]]: Start DFS from node 0, which leads to visiting nodes 2, 4, 5, then backtrack and visit node 3. Process remaining unvisited nodes 1, which leads to visiting node 3 (already visited). Stack after DFS: [1, 0, 3, 4, 5, 2]. Topological sort: [2, 5, 4, 3, 0, 1]. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 8. Space Complexity: O(V) for the visited array, stack, and recursion stack.

#### Default Input
```
V = 6
adj = [[2, 3], [3, 4], [4], [5], [5], []]
```

#### Code
```java
public List<Integer> topologicalSortDFS(int V, List<Integer>[] adj) {
    boolean[] vis = new boolean[V];
    Stack<Integer> st = new Stack<>();
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            topologicalSortDFSHelper(i, adj, vis, st);
        }
    }
    List<Integer> ans = new ArrayList<>();
    while (!st.isEmpty()) {
        ans.add(st.pop());
    }
    return ans;
}

private void topologicalSortDFSHelper(int node, List<Integer>[] adj, boolean[] vis, Stack<Integer> st) {
    vis[node] = true;
    
    for (int it : adj[node]) {
        if (!vis[it]) {
            topologicalSortDFSHelper(it, adj, vis, st);
        }
    }
    st.push(node);
}
```

## II. Directed Graph Ordering & Cycles

### Topological Sort (Kahn's Algorithm)
#### Description
Find topological sort using Kahn's Algorithm (BFS-based). Process nodes with no dependencies first, then their dependents. For example, with V=6 vertices and edges [[0,2],[0,3],[1,3],[1,4],[2,4],[3,5],[4,5]], we first identify vertices with no incoming edges (0,1), then repeatedly remove them and their outgoing edges, adding newly source vertices to the result. This gives an ordering like [0,1,2,3,4,5] where for every edge u→v, u appears before v. Kahn's algorithm has the advantage of detecting cycles - if we can't process all vertices, the graph must have a cycle and isn't a DAG.

#### Approach
Count in-degrees. Process nodes with 0 in-degree, reduce neighbors' in-degrees. Repeat until done. Steps: 1. Kahn's algorithm provides a BFS-based approach to perform topological sorting on a Directed Acyclic Graph (DAG). 2. The key idea is to repeatedly remove vertices with zero in-degree and their outgoing edges from the graph, adding them to the result order. 3. Implementation details: a. Calculate the in-degree (number of incoming edges) for each vertex. b. Enqueue all vertices with in-degree 0 (these are vertices with no dependencies). c. Iteratively dequeue vertices, add them to the result, and reduce the in-degree of their adjacent vertices. d. When a vertex's in-degree becomes 0, enqueue it for processing. 4. Algorithm steps: a. Calculate in-degree for each vertex. b. Initialize a queue and enqueue all vertices with in-degree 0. c. While the queue is not empty: i. Dequeue a vertex and add it to the result list. ii. For each adjacent vertex of the current vertex: Reduce its in-degree by 1. If its in-degree becomes 0, enqueue it. d. If the size of the result list equals the number of vertices, return the list. Otherwise, the graph has cycles (not a DAG). 5. Example with V = 6, adj = [[2,3],[3,4],[4],[5],[5],[]]: In-degrees: [0, 0, 1, 1, 2, 2]. Initially, nodes 0 and 1 have in-degree 0, so they're enqueued. Process node 0: Add to result, decrease in-degree of nodes 2 and 3. Process node 1: Add to result, decrease in-degree of nodes 3 and 4. Process node 2: Add to result, decrease in-degree of node 4. Process node 3: Add to result, decrease in-degree of node 5. Process node 4: Add to result, decrease in-degree of node 5. Process node 5: Add to result. Result: [0, 1, 2, 3, 4, 5]. 6. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. 7. Space Complexity: O(V) for the in-degree array and queue.

#### Default Input
```
V = 6
adj = [[2, 3], [3, 4], [4], [5], [5], []]
```

#### Code
```java
public List<Integer> topologicalSortKahn(int V, List<Integer>[] adj) {
    int[] inDegree = new int[V];
    for (int i = 0; i < V; i++) {
        for (int it : adj[i]) {
            inDegree[it]++;
        }
    }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < V; i++) {
        if (inDegree[i] == 0) {
            q.add(i);
        }
    }
    List<Integer> ans = new ArrayList<>();
    while (!q.isEmpty()) {
        int node = q.poll();
        ans.add(node);
        for (int it : adj[node]) {
            inDegree[it]--;
            if (inDegree[it] == 0) {
                q.add(it);
            }
        }
    }
    return ans;
}
```

## III. Shortest Path Algorithms

### Dijkstra's Shortest Path Algorithm
#### Description
Find shortest paths from a source to all vertices using Dijkstra's algorithm. It's like finding the fastest route from one city to all others. For example, with V=5 vertices and edges [[[1,2],[2,4]], [[2,1],[3,7]], [[4,3]], [[5,1]], []], where each edge is [destination,weight], and source=0: The shortest path to vertex 1 costs 2 (0→1), to vertex 2 costs 3 (0→1→2), to vertex 3 costs 9 (0→1→2→4→3), and to vertex 4 costs 6 (0→1→2→4). Dijkstra's algorithm works by repeatedly selecting the unvisited vertex with the smallest tentative distance and updating its neighbors' distances if a shorter path is found through the current vertex.

#### Approach
Use a priority queue to always process the closest unvisited vertex. Update neighbors' distances if a shorter path is found. Steps: 1. Dijkstra's algorithm is a greedy algorithm for finding the shortest paths from a source vertex to all other vertices in a weighted graph with non-negative edge weights. 2. The algorithm maintains a set of vertices whose shortest path from the source is already known and a priority queue of vertices to be processed. 3. Implementation details: a. Use a priority queue to always select the unvisited vertex with the smallest tentative distance. b. Use an array 'dist' to store the shortest distance from the source to each vertex. c. Initialize dist[source] = 0 and dist[v] = ∞ for all other vertices. d. Repeatedly select the unvisited vertex with the minimum distance (using priority queue) and relax its adjacent vertices. 4. Algorithm steps: a. Initialize dist[] with infinity for all vertices except the source (dist[S] = 0). b. Add the source vertex with distance 0 to the priority queue. c. While the priority queue is not empty: i. Extract the vertex with the minimum distance (u) from the queue. ii. If the extracted distance is greater than the current known distance, skip this vertex. iii. For each adjacent vertex v of u: If dist[u] + weight(u,v) < dist[v], update dist[v] and add v to the queue with its new distance. 5. Example with V = 5, adj = [[[1,2],[2,4]], [[2,1],[3,7]], [[4,3]], [[5,1]], []] and S = 0: Initially, dist = [0, ∞, ∞, ∞, ∞]. Process node 0: Update dist[1] = 2 and dist[2] = 4. Process node 1: Update dist[2] = min(4, 2+1) = 3, dist[3] = 9. Process node 2: Update dist[4] = 6. Process node 3, node 4: No updates. Final distances: [0, 2, 3, 9, 6]. 6. Time Complexity: O((V + E) log V) where V is the number of vertices and E is the number of edges in the graph. The log V factor comes from priority queue operations. 7. Space Complexity: O(V) for the distance array and the priority queue.

#### Default Input
```
V = 5
adj = [[[1, 2], [2, 4]], [[2, 1], [3, 7]], [[4, 3]], [[5, 1]], []]
S = 0
```

#### Code
```java
public List<Integer> dijkstra(int V, List<List<Integer>>[] adj, int S) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    int[] dist = new int[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[S] = 0;
    pq.add(new int[]{S, 0});
    while (!pq.isEmpty()) {
        int[] pair = pq.poll();
        int node = pair[0];
        int dis = pair[1];
        if (dis > dist[node]) continue;
        for (List<Integer> it : adj[node]) {
            int adjNode = it.get(0);
            int weight = it.get(1);
            if (dis + weight < dist[adjNode]) {
                dist[adjNode] = dis + weight;
                pq.add(new int[]{adjNode, dist[adjNode]});
            }
        }
    }
    List<Integer> result = new ArrayList<>();
    for (int d : dist) {
        result.add(d == Integer.MAX_VALUE ? -1 : d);
    }
    return result;
}
```

### Bellman-Ford Shortest Path Algorithm
#### Description
Find shortest paths using Bellman-Ford algorithm, which works with negative edge weights. Unlike Dijkstra's, it can detect negative cycles. For example, with V=5 vertices and edges [[0,1,5],[1,2,3],[2,3,1],[3,4,2],[4,0,-10]], where each edge is [source,destination,weight], and source=0: Initially, distances are [0,∞,∞,∞,∞]. After relaxing edges V-1 times, we get the shortest paths. Unlike Dijkstra's algorithm, Bellman-Ford can detect negative cycles by performing one more iteration - if any distance decreases further, there must be a negative cycle. In this example, there is a negative cycle (0→1→2→3→4→0) with total weight -10+5+3+1+2=-1.

#### Approach
Relax all edges V-1 times. Each relaxation updates distances if a shorter path is found. Steps: 1. The Bellman-Ford algorithm solves the single-source shortest path problem, similar to Dijkstra's algorithm, but with an important advantage: it can handle graphs with negative edge weights. 2. Unlike Dijkstra's algorithm which is greedy, Bellman-Ford is based on dynamic programming and relaxation of edges. 3. The core principle is: if there is a shortest path from source to any vertex using at most k edges, we can find it by considering paths using at most k-1 edges and then considering one more edge. 4. Implementation details: a. Initialize dist[source] = 0 and dist[v] = ∞ for all other vertices. b. Relax all edges V-1 times, where V is the number of vertices. c. In each iteration, for each edge (u,v) with weight w, if dist[u] + w < dist[v], update dist[v]. 5. Algorithm steps: a. Initialize dist[] with infinity for all vertices except the source (dist[S] = 0). b. Repeat V-1 times: i. For each edge (u,v) with weight w: If dist[u] + w < dist[v], update dist[v] = dist[u] + w. c. The shortest paths are stored in the dist[] array. d. To detect negative cycles, you would perform one more iteration. If any distance decreases, there's a negative cycle. 6. Example with V = 5, edges = [[0,1,5],[1,2,3],[2,3,1],[3,4,2],[4,0,-10]], S = 0: Initially, dist = [0, ∞, ∞, ∞, ∞]. After first few iterations: [0, 5, 8, 9, 11]. With the negative cycle through edge [4,0,-10], eventually: [0, 5, 8, 9, 11] → [-10, -5, -2, -1, 1] → ... 7. Time Complexity: O(V * E) where V is the number of vertices and E is the number of edges in the graph. 8. Space Complexity: O(V) for the distance array.

#### Default Input
```
V = 5
edges = [[0, 1, 5], [1, 2, 3], [2, 3, 1], [3, 4, 2], [4, 0, -10]]
S = 0
```

#### Code
```java
public List<Integer> bellmanFord(int V, List<List<Integer>> edges, int S) {
    int[] dist = new int[V];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[S] = 0;
    for (int i = 0; i < V - 1; i++) {
        for (List<Integer> edge : edges) {
            int u = edge.get(0);
            int v = edge.get(1);
            int wt = edge.get(2);
            if (dist[u] != Integer.MAX_VALUE && dist[u] + wt < dist[v]) {
                dist[v] = dist[u] + wt;
            }
        }
    }
    List<Integer> result = new ArrayList<>();
    for (int d : dist) {
        result.add(d == Integer.MAX_VALUE ? -1 : d);
    }
    return result;
}
```

### Floyd-Warshall All-Pairs Shortest Path
#### Description
Find shortest paths between all pairs of vertices using Floyd-Warshall. It's like finding the shortest route between every pair of cities. For example, given a graph with matrix [[0,3,-1,-1],[2,0,-1,1],[-1,7,0,2],[6,-1,-1,0]], where -1 represents no direct edge and other values represent edge weights: Initially, vertices 0 and 2 have no direct path (-1), but through vertex 1, they can be connected with cost 5 (0→1→2). The algorithm considers each vertex as an intermediate point and updates shortest paths accordingly. After processing all vertices, we get the minimum distance between every pair. Floyd-Warshall can also detect negative cycles if any diagonal element becomes negative after completion.

#### Approach
For each intermediate vertex k, check if going through k gives a shorter path between any pair. Update if better. Steps: 1. The Floyd-Warshall algorithm finds the shortest paths between all pairs of vertices in a weighted graph with positive or negative edge weights (but no negative cycles). 2. Unlike Dijkstra's and Bellman-Ford which are single-source shortest path algorithms, Floyd-Warshall solves the all-pairs shortest path problem in one execution. 3. The algorithm is based on dynamic programming and uses a simple but powerful insight: if there is a shorter path from i to j that goes through vertex k, we should update our shortest path. 4. Implementation details: a. The input is a matrix where matrix[i][j] represents the weight of the edge from vertex i to vertex j. -1 typically indicates no direct edge. b. The algorithm progressively improves the shortest path estimate between each pair of vertices by considering intermediate vertices. 5. Algorithm steps: a. Initialize the distance matrix with the given adjacency matrix (direct edge weights). b. For each vertex k (as an intermediate vertex): i. For each pair of vertices i and j: If there is a path from i to k and from k to j (i.e., they are not -1): If there is no direct path from i to j (-1) OR if the path through k is shorter: Update matrix[i][j] to matrix[i][k] + matrix[k][j]. 6. Example with matrix = [[0,3,-1,-1],[2,0,-1,1],[-1,7,0,2],[6,-1,-1,0]]: For k=0 (vertex 0 as intermediate): Checking path from 1 to 3: No direct edge (matrix[1][3]=1), through 0: matrix[1][0]=2 + matrix[0][3]=-1 (no path). No update. For k=1 (vertex 1 as intermediate): Checking path from 0 to 3: No direct edge (matrix[0][3]=-1), through 1: matrix[0][1]=3 + matrix[1][3]=1 = 4. Update matrix[0][3]=4. Continue for all intermediate vertices and pairs. 7. Time Complexity: O(V³) where V is the number of vertices in the graph. 8. Space Complexity: O(V²) for the distance matrix, but the algorithm can be implemented in-place.

#### Default Input
```
matrix = [[0, 3, -1, -1], [2, 0, -1, 1], [-1, 7, 0, 2], [6, -1, -1, 0]]
```

#### Code
```java
public int[][] floydWarshall(int[][] matrix) {
    int n = matrix.length;
    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (matrix[i][k] != -1 && matrix[k][j] != -1) {
                    if (matrix[i][j] == -1 || matrix[i][k] + matrix[k][j] < matrix[i][j]) {
                        matrix[i][j] = matrix[i][k] + matrix[k][j];
                    }
                }
            }
        }
    }
    return matrix;
}
```

## IV. Minimum Spanning Trees (MST)

### Kruskal's Minimum Spanning Tree
#### Description
Find the minimum spanning tree weight using Kruskal's algorithm. Sort edges by weight, add smallest edges that don't create cycles. It's like building the cheapest network connecting all cities. For example, with V=4 vertices and edges [[0,1,10],[0,2,6],[0,3,5],[1,3,15],[2,3,4]], where each edge is [u,v,weight]: Sort edges by weight: [2-3:4, 0-3:5, 0-2:6, 0-1:10, 1-3:15]. Process edges in order: Add 2-3(4), add 0-3(5), skip 0-2(6) as it would create cycle, add 0-1(10), skip 1-3(15). The MST weight is 4+5+10=19. Kruskal's algorithm greedily adds the smallest weight edge that doesn't create a cycle.

#### Approach
Sort edges by weight. Process smallest edges first. Use Union-Find to check if adding an edge creates a cycle. Steps: 1. Kruskal's algorithm finds a minimum spanning tree (MST) for a connected, undirected graph with weighted edges. An MST is a subset of edges that connects all vertices with the minimum possible total edge weight and no cycles. 2. The algorithm uses a greedy approach: it sorts all edges by weight and iteratively adds the smallest edge that doesn't create a cycle. 3. To efficiently check if adding an edge creates a cycle, Kruskal's algorithm uses the Union-Find (Disjoint Set) data structure. 4. Implementation details: a. Sort all edges in non-decreasing order of their weight. b. Use a Union-Find data structure to detect cycles and keep track of connected components. c. Initialize each vertex as a separate component (parent[i] = i). d. Iterate through sorted edges and include an edge in the MST if it doesn't form a cycle with the edges already included. 5. Algorithm steps: a. Sort all edges in non-decreasing order of their weight. b. Initialize MST weight to 0 and Union-Find data structure. c. For each edge (u,v) with weight w in the sorted order: i. If including this edge doesn't create a cycle (i.e., u and v are in different connected components): Add it to the MST (union the sets containing u and v). Add its weight to the MST weight. d. Return the total weight of the MST. 6. Example with V = 4, edges = [[0,1,10],[0,2,6],[0,3,5],[1,3,15],[2,3,4]]: Sorted edges: [2,3,4], [0,3,5], [0,2,6], [0,1,10], [1,3,15]. Process [2,3,4]: Add to MST, mstWt = 4. Process [0,3,5]: Add to MST, mstWt = 4 + 5 = 9. Process [0,2,6]: Skip (would create a cycle with edges [2,3,4] and [0,3,5]). Process [0,1,10]: Add to MST, mstWt = 9 + 10 = 19. Process [1,3,15]: Skip (would create a cycle). Final MST weight: 19. 7. Time Complexity: O(E log E) where E is the number of edges in the graph. Sorting the edges takes O(E log E) time. 8. Space Complexity: O(V) for the Union-Find data structure.

#### Default Input
```
V = 4
edges = [[0, 1, 10], [0, 2, 6], [0, 3, 5], [1, 3, 15], [2, 3, 4]]
```

#### Code
```java
public int kruskal(int V, List<List<Integer>> edges) {
    Collections.sort(edges, (a, b) -> a.get(2) - b.get(2));
    int[] parent = new int[V];
    int[] rank = new int[V];
    for (int i = 0; i < V; i++) {
        parent[i] = i;
    }
    int mstWt = 0;
    for (List<Integer> edge : edges) {
        int u = edge.get(0);
        int v = edge.get(1);
        int wt = edge.get(2);
        if (findPar(u, parent) != findPar(v, parent)) {
            union(u, v, parent, rank);
            mstWt += wt;
        }
    }
    return mstWt;
}

private int findPar(int u, int[] parent) {
    if (u == parent[u]) return u;
    return parent[u] = findPar(parent[u], parent);
}

private void union(int u, int v, int[] parent, int[] rank) {
    u = findPar(u, parent);
    v = findPar(v, parent);
    
    if (rank[u] < rank[v]) {
        parent[u] = v;
    } else if (rank[v] < rank[u]) {
        parent[v] = u;
    } else {
        parent[v] = u;
        rank[u]++;
    }
}
```

### Prim's Minimum Spanning Tree
#### Description
Find the minimum spanning tree weight using Prim's algorithm. Grow the MST from one vertex, always adding the cheapest edge connecting to a new vertex. It's like building a network starting from one city. For example, with V=5 vertices and edges [[[1,2],[2,3]], [[0,2],[3,4]], [[0,3],[4,5]], [[1,4],[4,1]], [[2,5],[3,1]]], where each edge list contains [destination,weight]: Start from vertex 0, add edge 0-1(2), then 1-3(4), then 3-4(1), then 2-4(5). The MST weight is 2+4+1+5=12. Unlike Kruskal's which sorts all edges, Prim's algorithm grows the MST from a starting vertex, always adding the lowest weight edge that connects a vertex in the MST to a vertex outside it.

#### Approach
Start from a vertex. Use priority queue to always pick the cheapest edge to an unvisited vertex. Steps: 1. Prim's algorithm is another greedy approach for finding a minimum spanning tree (MST) in a connected, undirected graph with weighted edges. 2. Unlike Kruskal's which processes edges globally, Prim's algorithm grows the MST from a single vertex, adding the lowest-weight edge that connects a vertex in the MST to a vertex outside the MST. 3. The algorithm maintains two sets of vertices: those already included in the MST and those not yet included. 4. Implementation details: a. Use a priority queue to efficiently find the next minimum-weight edge to add to the MST. b. Use a boolean array to keep track of vertices already included in the MST. c. Start from any vertex (typically 0) and greedily select the next vertex to include based on edge weights. 5. Algorithm steps: a. Initialize a priority queue (to store vertices with their edge weights), a visited array, and MST weight. b. Add the starting vertex (0) to the queue with weight 0. c. While the queue is not empty: i. Extract the vertex with the minimum edge weight. ii. If it's already visited, skip it (to avoid cycles). iii. Mark it as visited and add its edge weight to the MST weight. iv. Add all its unvisited adjacent vertices to the priority queue. 6. Example with V = 5, adj = [[[1,2],[2,3]], [[0,2],[3,4]], [[0,3],[4,5]], [[1,4],[4,1]], [[2,5],[3,1]]]: Start at vertex 0 with weight 0: Add to MST, sum = 0. Add its adjacent vertices to queue: (1,2), (2,3). Process vertex 1 (min weight): Add to MST, sum = 0+2 = 2. Add its adjacent unvisited vertex to queue: (3,4). Process vertex 2 (next min weight): Add to MST, sum = 2+3 = 5. Add its adjacent unvisited vertex to queue: (4,5). Process vertex 4 (next min weight): Add to MST, sum = 5+1 = 6 (from edge 3-4). Process vertex 3 (next min weight): Add to MST, sum = 6+1 = 7. All vertices are now in the MST with total weight 7. 7. Time Complexity: O(E log V) where E is the number of edges and V is the number of vertices in the graph. The log V factor comes from priority queue operations. 8. Space Complexity: O(V) for the visited array and priority queue.

#### Default Input
```
V = 5
adj = [[[1, 2], [2, 3]], [[0, 2], [3, 4]], [[0, 3], [4, 5]], [[1, 4], [4, 1]], [[2, 5], [3, 1]]]
```

#### Code
```java
public int prim(int V, List<List<Integer>>[] adj) {
    PriorityQueue<int[]> pq = new PriorityQueue<>((a, b) -> a[1] - b[1]);
    boolean[] vis = new boolean[V];
    pq.add(new int[]{0, 0});
    int sum = 0;
    while (!pq.isEmpty()) {
        int[] pair = pq.poll();
        int node = pair[0];
        int wt = pair[1];
        if (vis[node]) continue;
        vis[node] = true;
        sum += wt;
        for (List<Integer> it : adj[node]) {
            int adjNode = it.get(0);
            int adjWt = it.get(1);
            if (!vis[adjNode]) {
                pq.add(new int[]{adjNode, adjWt});
            }
        }
    }
    return sum;
}
```

## V. Connectivity & Critical Points

### Number of Islands
#### Description
Count islands in a 2D grid. An island is connected land cells surrounded by water. It's like counting separate landmasses on a map. For example, in grid [['1','1','0','0','0'],['1','1','0','0','0'],['0','0','1','0','0'],['0','0','0','1','1']]: The top-left has an island of size 4 (connected '1's), middle has an isolated island of size 1, and bottom-right has an island of size 2. Total count is 3 islands. When we find a land cell, we use DFS to mark all connected land cells as visited (changing them to '0') to avoid counting them again, then continue searching for more islands.

#### Approach
Scan the grid. When you find land, use DFS to mark all connected land as visited. Count each new island found. Steps: 1. An island in a 2D grid is a group of connected '1's (land) surrounded by '0's (water) or the edges of the grid. Two cells are considered connected if they are horizontally or vertically adjacent. 2. The task is to count the total number of distinct islands in the grid. 3. The solution uses a Depth-First Search (DFS) approach to identify and mark islands. 4. Implementation details: a. Traverse the entire grid cell by cell. b. When a land cell ('1') is found, increment the island counter and use DFS to mark all connected land cells as visited (by changing them to '0'). c. The DFS ensures that all cells belonging to the same island are visited and marked in a single traversal. 5. Algorithm steps: a. Initialize a counter for the number of islands. b. Iterate through each cell in the grid: i. If the current cell is land ('1'): Increment the island counter. Call DFS to mark all connected land cells as visited. c. In the DFS function: i. Check boundary conditions and if the current cell is land. ii. Mark the current cell as water ('0') to indicate it has been visited. iii. Recursively call DFS for the four adjacent cells (up, down, left, right). 6. Example with grid = [['1','1','0','0','0'],['1','1','0','0','0'],['0','0','1','0','0'],['0','0','0','1','1']]: First island: (0,0), (0,1), (1,0), (1,1) - Connected land cells in the top-left. Second island: (2,2) - A single land cell. Third island: (3,3), (3,4) - Connected land cells in the bottom-right. Total islands: 3. 7. Time Complexity: O(N × M) where N is the number of rows and M is the number of columns in the grid. Each cell is processed exactly once. 8. Space Complexity: O(N × M) in the worst case for the recursion stack when the grid is filled with land cells.

#### Default Input
```
grid = [['1', '1', '0', '0', '0'], ['1', '1', '0', '0', '0'], ['0', '0', '1', '0', '0'], ['0', '0', '0', '1', '1']]
```

#### Code
```java
public int numIslands(char[][] grid) {
    int n = grid.length;
    int m = grid[0].length;
    int count = 0;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (grid[i][j] == '1') {
                count++;
                dfsIslands(i, j, grid);
            }
        }
    }
    return count;
}

private void dfsIslands(int i, int j, char[][] grid) {
    if (i < 0 || i >= grid.length || j < 0 || j >= grid[0].length || grid[i][j] == '0') {
        return;
    }
    
    grid[i][j] = '0';
    dfsIslands(i + 1, j, grid);
    dfsIslands(i - 1, j, grid);
    dfsIslands(i, j + 1, grid);
    dfsIslands(i, j - 1, grid);
}
```

### Flood Fill Algorithm
#### Description
Perform a flood fill - change the color of a starting cell and all connected cells of the same color. It's like the paint bucket tool in image editors. For example, with image [[1,1,1],[1,1,0],[1,0,1]], starting position (1,1), and new color 2: The starting cell has color 1, so we change it and all connected cells with color 1 to color 2, resulting in [[2,2,2],[2,2,0],[2,0,1]]. Cells are connected if they are adjacent horizontally or vertically. The flood fill is similar to the bucket tool in painting applications, where clicking a pixel changes its color and all connected pixels of the same color.

#### Approach
Start from given cell. Use DFS to change all connected cells with the same original color to the new color. Steps: 1. The flood fill algorithm is similar to the bucket/paint fill tool in graphics editing programs. It changes all connected cells of the same color to a new color, starting from a specified cell. 2. A cell is connected to another cell if they are adjacent horizontally or vertically (4-directional). 3. The solution uses a Depth-First Search (DFS) approach to find and color all connected cells with the same original color. 4. Implementation details: a. Record the original color of the starting cell. b. If the original color is already the target color, return the image unchanged (to avoid unnecessary processing and potential infinite recursion). c. Use DFS to traverse and color all connected cells with the same original color. 5. Algorithm steps: a. Get the original color of the starting cell (sr, sc). b. If the original color is the same as the target color, return the image unchanged. c. Call the DFS function starting from (sr, sc). d. In the DFS function: i. Check boundary conditions and if the current cell has the original color. ii. Change the color of the current cell to the target color. iii. Recursively call DFS for the four adjacent cells (up, down, left, right). 6. Example with image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2: Original color at (1,1) is 1. DFS starts at (1,1) and colors it to 2. DFS explores connected cells with color 1: (0,0), (0,1), (0,2), (1,0), (2,0). After flood fill: [[2,2,2],[2,2,0],[2,0,1]]. 7. Time Complexity: O(N × M) where N is the number of rows and M is the number of columns in the image. In the worst case, if all cells have the same color, we visit each cell once. 8. Space Complexity: O(N × M) in the worst case for the recursion stack when the entire image has the same color.

#### Default Input
```
image = [[1, 1, 1], [1, 1, 0], [1, 0, 1]]
sr = 1
sc = 1
color = 2
```

#### Code
```java
public int[][] floodFill(int[][] image, int sr, int sc, int color) {
    int oldColor = image[sr][sc];
    if (oldColor == color) return image;
    dfsFloodFill(sr, sc, image, oldColor, color);
    return image;
}

private void dfsFloodFill(int i, int j, int[][] image, int oldColor, int newColor) {
    if (i < 0 || i >= image.length || j < 0 || j >= image[0].length || image[i][j] != oldColor) {
        return;
    }
    
    image[i][j] = newColor;
    dfsFloodFill(i + 1, j, image, oldColor, newColor);
    dfsFloodFill(i - 1, j, image, oldColor, newColor);
    dfsFloodFill(i, j + 1, image, oldColor, newColor);
    dfsFloodFill(i, j - 1, image, oldColor, newColor);
}
```

### Critical Connections (Bridges) in a Network
#### Description
Find all critical connections (bridges) in a graph. A bridge is an edge whose removal disconnects the graph. It's like finding critical links in a network. For example, with n = 5 vertices and connections = [[0,1],[1,2],[2,0],[1,3],[3,4]]: The edge [1,3] is a bridge because removing it would disconnect vertices 3 and 4 from the rest of the graph. Edge [3,4] is also a bridge. Other edges like [0,1] are not bridges because their removal wouldn't disconnect the graph (there are alternative paths). Similar to finding articulation points, but here we look for edges instead of vertices. Uses DFS to track discovery times and lowest reachable times - if for an edge (u,v), the lowest time of v is strictly greater than discovery time of u, then (u,v) is a bridge.

#### Approach
Use DFS with discovery time and low time. An edge is a bridge if removing it disconnects the graph. Steps: 1. A critical connection (or bridge) in an undirected connected graph is an edge whose removal would increase the number of connected components in the graph. 2. These connections are critical in network analysis as they represent single points of failure in a connected system. 3. The algorithm uses a modified Depth-First Search (DFS) to identify bridges, similar to finding articulation points, using two key concepts: a. Discovery time (tin): The time (or order) in which a node is first visited during DFS. b. Low time (low): The earliest discovery time reachable from a node via its subtree in the DFS traversal. 4. Implementation details: a. Use arrays to track visited nodes, discovery times, and low times. b. The key insight is that an edge (u, v) is a bridge if and only if there is no back edge from v or any of its descendants to u or any of its ancestors. In other words, if low[v] > tin[u], the edge (u, v) is a bridge. 5. Algorithm steps: a. Build an adjacency list representation of the graph from the given connections. b. Initialize visited, tin (discovery time), and low arrays. Start a timer at 0. c. For each unvisited vertex, call the DFS function starting with the vertex. d. In the DFS function: i. Mark the current node as visited and set its discovery and low time to the current timer value. ii. For each adjacent node: If it's the parent, skip it. If it's not visited, recursively call DFS and update the current node's low time if needed. After the DFS call, if low[adjacent] > tin[current], the edge (current, adjacent) is a bridge. If an adjacent node is already visited, update the current node's low time if possible. 6. Example with n = 5, connections = [[0,1],[1,2],[2,0],[1,3],[3,4]]: The edge (1,3) is a bridge because its removal disconnects node 3 and 4 from the rest of the graph. The edge (3,4) is also a bridge for the same reason. Result: [[1,3],[3,4]]. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. We perform a single DFS traversal. 8. Space Complexity: O(V + E) for the adjacency list and various arrays used to track node properties.

#### Default Input
```
n = 5
connections = [[0, 1], [1, 2], [2, 0], [1, 3], [3, 4]]
```

#### Code
```java
public List<List<Integer>> criticalConnections(int n, List<List<Integer>> connections) {
    List<Integer>[] adj = new List[n];
    for (int i = 0; i < n; i++) {
        adj[i] = new ArrayList<>();
    }
    for (List<Integer> connection : connections) {
        adj[connection.get(0)].add(connection.get(1));
        adj[connection.get(1)].add(connection.get(0));
    }
    boolean[] vis = new boolean[n];
    int[] tin = new int[n];
    int[] low = new int[n];
    int timer = 0;
    List<List<Integer>> bridges = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        if (!vis[i]) {
            dfsBridges(i, -1, adj, vis, tin, low, timer, bridges);
        }
    }
    return bridges;
}

private void dfsBridges(int node, int parent, List<Integer>[] adj, boolean[] vis, 
                       int[] tin, int[] low, int timer, List<List<Integer>> bridges) {
    vis[node] = true;
    tin[node] = low[node] = timer++;
    for (int it : adj[node]) {
        if (it == parent) continue;
        if (!vis[it]) {
            dfsBridges(it, node, adj, vis, tin, low, timer, bridges);
            low[node] = Math.min(low[node], low[it]);
            if (low[it] > tin[node]) {
                bridges.add(Arrays.asList(node, it));
            }
        } else {
            low[node] = Math.min(low[node], tin[it]);
        }
    }
}
```

## VI. Other Graph Applications & Structures

### Course Schedule (Can Finish All Courses)
#### Description
Check if you can finish all courses given prerequisites. It's like checking if you can complete tasks with dependencies. For example, with numCourses = 2 and prerequisites = [[1,0]]: To take course 1, you need to take course 0 first. This is possible: take course 0, then take course 1. However, if prerequisites = [[1,0],[0,1]]: To take course 1, you need course 0, but to take course 0, you need course 1. This creates a cycle, making it impossible to complete all courses. The problem reduces to detecting cycles in a directed graph - if there's a cycle, it's impossible to finish all courses.

#### Approach
Model courses as a graph. Check for cycles - if there's a cycle, you can't finish all courses. Steps: 1. The problem is essentially asking if there is a valid way to complete all courses, given the prerequisite relationships between them. 2. This can be modeled as a directed graph problem where each course is a vertex, and there is a directed edge from course A to course B if B is a prerequisite for A. 3. The key insight is that we can finish all courses if and only if there is no cycle in the directed graph. If there is a cycle, it means there is a circular dependency between courses, which makes it impossible to complete them all. 4. Implementation details: a. Build an adjacency list representation of the graph from the prerequisites. b. Use a cycle detection algorithm (such as DFS) to check if the directed graph contains any cycles. 5. Algorithm steps: a. Create an adjacency list representation of the graph where adj[i] contains all courses that have course i as a prerequisite. b. Use the isCyclicDFS function to check if the directed graph contains a cycle. c. Return true if no cycle is found (all courses can be finished), otherwise return false. 6. Example with numCourses = 2, prerequisites = [[1,0]] (meaning course 1 has course 0 as a prerequisite): Build adjacency list: adj[0] = [1], adj[1] = []. Check for cycles: No cycle found. Result: true (all courses can be finished). 7. Time Complexity: O(V + E) where V is the number of courses (vertices) and E is the number of prerequisites (edges) in the graph. 8. Space Complexity: O(V + E) for the adjacency list and visited arrays.

#### Default Input
```
numCourses = 2
prerequisites = [[1, 0]]
```

#### Code
```java
public boolean canFinish(int numCourses, List<List<Integer>> prerequisites) {
    List<Integer>[] adj = new List[numCourses];
    for (int i = 0; i < numCourses; i++) {
        adj[i] = new ArrayList<>();
    }
    for (List<Integer> pre : prerequisites) {
        adj[pre.get(1)].add(pre.get(0));
    }
    return !isCyclicDFS(numCourses, adj);
}

private boolean isCyclicDFS(int V, List<Integer>[] adj) {
    boolean[] vis = new boolean[V];
    boolean[] dfsVis = new boolean[V];
    
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            if (isCyclicDFSHelper(i, adj, vis, dfsVis)) {
                return true;
            }
        }
    }
    return false;
}

private boolean isCyclicDFSHelper(int node, List<Integer>[] adj, boolean[] vis, boolean[] dfsVis) {
    vis[node] = true;
    dfsVis[node] = true;
    
    for (int it : adj[node]) {
        if (!vis[it]) {
            if (isCyclicDFSHelper(it, adj, vis, dfsVis)) {
                return true;
            }
        } else if (dfsVis[it]) {
            return true;
        }
    }
    dfsVis[node] = false;
    return false;
}
```

### Course Schedule II (Find Order)
#### Description
Find the order to take courses given prerequisites. It's like scheduling tasks with dependencies. For example, with numCourses = 4 and prerequisites = [[1,0],[2,0],[3,1],[3,2]]: Course 0 has no prerequisites, courses 1 and 2 need course 0, and course 3 needs both 1 and 2. A valid order would be [0,1,2,3] or [0,2,1,3]. For prerequisites = [[1,0],[0,1]], no valid order exists because courses 0 and 1 form a cycle. The problem is equivalent to finding a topological sort in a directed graph - if a cycle exists, no valid order is possible.

#### Approach
Use topological sort to find course order. If there's a cycle, return empty array. Steps: 1. This problem extends the Course Schedule problem by not only determining if all courses can be finished, but also finding a valid order in which they should be taken. 2. The order in which courses should be taken is essentially a topological sort of the directed graph representing the course dependencies. 3. Topological sorting gives a linear ordering of vertices such that for every directed edge u→v, u comes before v in the ordering. This is exactly what we need for the course order. 4. Implementation details: a. Build an adjacency list representation of the graph from the prerequisites. b. Use Kahn's algorithm (BFS-based topological sort) to find a valid course order. c. If a valid topological sort doesn't exist (i.e., there's a cycle), return an empty list. 5. Algorithm steps: a. Create an adjacency list representation of the graph where adj[i] contains all courses that have course i as a prerequisite. b. Use the topologicalSortKahn function to find a topological ordering of the courses. c. If the size of the result is equal to numCourses, return the result. Otherwise, there is a cycle, and we return an empty list. 6. Example with numCourses = 2, prerequisites = [[1,0]] (meaning course 1 has course 0 as a prerequisite): Build adjacency list: adj[0] = [1], adj[1] = []. Apply Kahn's algorithm: Calculate in-degrees: inDegree[0] = 0, inDegree[1] = 1. Add course 0 to queue (it has in-degree 0). Process course 0: Add to result, reduce in-degree of course 1 to 0. Add course 1 to queue. Process course 1: Add to result. Final order: [0, 1]. 7. Time Complexity: O(V + E) where V is the number of courses (vertices) and E is the number of prerequisites (edges) in the graph. 8. Space Complexity: O(V + E) for the adjacency list, queue, and result list.

#### Default Input
```
numCourses = 2
prerequisites = [[1, 0]]
```

#### Code
```java
public List<Integer> findOrder(int numCourses, List<List<Integer>> prerequisites) {
    List<Integer>[] adj = new List[numCourses];
    for (int i = 0; i < numCourses; i++) {
        adj[i] = new ArrayList<>();
    }
    for (List<Integer> pre : prerequisites) {
        adj[pre.get(1)].add(pre.get(0));
    }
    List<Integer> result = topologicalSortKahn(numCourses, adj);
    return result.size() == numCourses ? result : new ArrayList<>();
}

private List<Integer> topologicalSortKahn(int V, List<Integer>[] adj) {
    int[] inDegree = new int[V];
    for (int i = 0; i < V; i++) {
        for (int it : adj[i]) {
            inDegree[it]++;
        }
    }
    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < V; i++) {
        if (inDegree[i] == 0) {
            q.add(i);
        }
    }
    List<Integer> ans = new ArrayList<>();
    while (!q.isEmpty()) {
        int node = q.poll();
        ans.add(node);
        for (int it : adj[node]) {
            inDegree[it]--;
            if (inDegree[it] == 0) {
                q.add(it);
            }
        }
    }
    return ans;
}
```

### Number of Provinces
#### Description
Count the number of provinces (connected groups of cities). It's like counting separate regions on a map. For example, with isConnected = [[1,1,0],[1,1,0],[0,0,1]]: Cities 0 and 1 are connected forming one province, city 2 forms another province alone, so return 2 provinces. For isConnected = [[1,0,0],[0,1,0],[0,0,1]], each city is isolated, forming its own province, so return 3 provinces. The problem is equivalent to finding the number of connected components in an undirected graph.

#### Approach
Use DFS to find all connected components. Count each new component found. Steps: 1. A province is a group of directly or indirectly connected cities, with no other cities outside of the group. In graph theory terms, it's a connected component in an undirected graph. 2. The problem provides an adjacency matrix representation of the graph where isConnected[i][j] = 1 indicates that city i and city j are directly connected, and isConnected[i][j] = 0 indicates they are not directly connected. 3. The solution uses a Depth-First Search (DFS) approach to identify all connected components in the graph. 4. Implementation details: a. Use a boolean array 'vis' to keep track of visited nodes. b. For each unvisited node, increment the province counter and use DFS to mark all nodes in that province as visited. 5. Algorithm steps: a. Initialize a counter for the number of provinces and a visited array. b. For each node i from 0 to n-1: i. If node i has not been visited: Increment the province counter. Call DFS to mark all nodes in the same province as visited. c. In the DFS function: i. Mark the current node as visited. ii. For each adjacent node (as indicated by the adjacency matrix), if it's not visited, recursively call DFS. 6. Example with isConnected = [[1,1,0],[1,1,0],[0,0,1]]: Start with node 0: Mark 0 as visited, DFS also visits node 1. Count = 1. Node 1 is already visited, skip. Node 2 is not visited: Mark 2 as visited. Count = 2. Final count: 2 provinces ([0,1] and [2]). 7. Time Complexity: O(n²) where n is the number of cities (nodes). We potentially visit each node once and for each node, we check its connection with all other nodes. 8. Space Complexity: O(n) for the visited array and the recursion stack.

#### Default Input
```
isConnected = [[1, 1, 0], [1, 1, 0], [0, 0, 1]]
```

#### Code
```java
public int numProvinces(int[][] isConnected) {
    int n = isConnected.length;
    boolean[] vis = new boolean[n];
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (!vis[i]) {
            count++;
            dfsProvinces(i, isConnected, vis);
        }
    }
    return count;
}

private void dfsProvinces(int node, int[][] isConnected, boolean[] vis) {
    vis[node] = true;
    
    for (int i = 0; i < isConnected.length; i++) {
        if (isConnected[node][i] == 1 && !vis[i]) {
            dfsProvinces(i, isConnected, vis);
        }
    }
}
```

### Rotting Oranges
#### Description
Find minimum time for all fresh oranges to rot. Rotten oranges spread to adjacent fresh ones each minute. It's like a spreading infection. For example, with grid = [[2,1,1],[1,1,0],[0,1,1]]: At minute 0, only one orange is rotten. At minute 1, the orange at (0,1) becomes rotten. At minute 2, oranges at (0,2) and (1,1) become rotten. At minute 3, the orange at (2,1) becomes rotten. At minute 4, the last orange at (2,2) becomes rotten. Return 4. If grid = [[2,1,1],[0,1,1],[1,0,1]], return -1 because the orange at (2,0) can never become rotten.

#### Approach
Use BFS to simulate rotting minute by minute. Start with all rotten oranges in queue. Each minute, rot adjacent fresh oranges. Steps: 1. In this problem, we have a grid where each cell can contain: 0: representing an empty cell. 1: representing a fresh orange. 2: representing a rotten orange. 2. Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten. We need to find the minimum time until no fresh oranges are left, or return -1 if it's impossible. 3. This is a classic scenario for using Breadth-First Search (BFS) to simulate the rotting process level by level (or minute by minute). 4. Implementation details: a. Use a queue to keep track of all initially rotten oranges. b. Count the number of fresh oranges at the beginning. c. Perform BFS to rot adjacent fresh oranges minute by minute. d. Keep track of the minutes elapsed and the number of fresh oranges left. 5. Algorithm steps: a. Initialize a queue for BFS and count all fresh oranges. b. If there are no fresh oranges initially, return 0 (no time needed). c. Add all initially rotten oranges to the queue. d. Perform BFS: i. For each minute, process all rotten oranges in the queue. ii. For each rotten orange, check its four adjacent cells. iii. If an adjacent cell contains a fresh orange, rot it, add it to the queue, and decrease the fresh orange count. e. After BFS, if there are still fresh oranges left, return -1 (impossible to rot all oranges). f. Otherwise, return the time elapsed. 6. Example with grid = [[2,1,1],[1,1,0],[0,1,1]]: Initially: 1 rotten orange, 5 fresh oranges. Minute 1: Orange at (0,1) becomes rotten. 4 fresh oranges left. Minute 2: Oranges at (0,2) and (1,1) become rotten. 2 fresh oranges left. Minute 3: Orange at (2,1) becomes rotten. 1 fresh orange left. Minute 4: Orange at (2,2) becomes rotten. 0 fresh oranges left. Result: 4 minutes. 7. Time Complexity: O(N × M) where N is the number of rows and M is the number of columns in the grid. Each cell is processed at most once. 8. Space Complexity: O(N × M) for the queue in the worst case if all cells contain rotten oranges initially.

#### Default Input
```
grid = [[2, 1, 1], [1, 1, 0], [0, 1, 1]]
```

#### Code
```java
public int orangesRotting(int[][] grid) {
    int n = grid.length;
    int m = grid[0].length;
    Queue<int[]> q = new LinkedList<>();
    int fresh = 0;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < m; j++) {
            if (grid[i][j] == 2) {
                q.add(new int[]{i, j});
            } else if (grid[i][j] == 1) {
                fresh++;
            }
        }
    }
    if (fresh == 0) return 0;
    int time = 0;
    int[][] dirs = {{-1, 0}, {1, 0}, {0, -1}, {0, 1}};
    while (!q.isEmpty() && fresh > 0) {
        int size = q.size();
        time++;
        for (int i = 0; i < size; i++) {
            int[] curr = q.poll();
            for (int[] dir : dirs) {
                int newRow = curr[0] + dir[0];
                int newCol = curr[1] + dir[1];
                if (newRow >= 0 && newRow < n && newCol >= 0 && newCol < m && grid[newRow][newCol] == 1) {
                    grid[newRow][newCol] = 2;
                    q.add(new int[]{newRow, newCol});
                    fresh--;
                }
            }
        }
    }
    return fresh == 0 ? time : -1;
}
```

### Word Ladder Length
#### Description
Find the shortest word transformation sequence. Change one letter at a time to transform beginWord into endWord. It's like finding the shortest path in a word network. For example, with beginWord = 'hit', endWord = 'cog', and wordList = ['hot','dot','dog','lot','log','cog']: The shortest transformation is 'hit' → 'hot' → 'dot' → 'dog' → 'cog', length 5. Each step changes exactly one letter: hit→hot (i→o), hot→dot (h→d), dot→dog (t→g), dog→cog (d→c). If endWord is not in wordList or no such sequence exists (like if beginWord = 'hit', endWord = 'cog', wordList = ['hot','dot','tog']), return 0. The problem can be solved using BFS to find the shortest path in a graph where words are nodes and edges connect words differing by one letter.

#### Approach
Use BFS to find shortest path. Model words as graph nodes. Change one letter at a time and check if result is in word list. Steps: 1. The Word Ladder problem asks for the length of the shortest transformation sequence from beginWord to endWord, where in each step, we can change exactly one letter of the word and the result must be a word in the given word list. 2. This can be modeled as a graph problem, where each word is a node, and there is an edge between two words if they differ by exactly one letter. 3. Since we want the shortest transformation sequence, Breadth-First Search (BFS) is the ideal approach as it explores all possible paths level by level. 4. Implementation details: a. Use a HashSet to store the words from the word list for O(1) lookup. b. Use a queue for BFS traversal to explore words level by level. c. For each word in the queue, try changing each character to all possible letters (a-z) and check if the resulting word is in the word list. d. Remove words from the set once they are visited to avoid cycles. 5. Algorithm steps: a. Check if the endWord is in the word list. If not, return 0 (no transformation sequence possible). b. Initialize a queue with the beginWord and a level counter to 1. c. While the queue is not empty: i. For each word in the current level: If it equals the endWord, return the current level (transformation sequence length). Try changing each character of the word to all possible letters (a-z). If a new word is in the word list, add it to the queue and remove it from the set to mark it as visited. ii. Increment the level counter. d. If the queue becomes empty without finding the endWord, return 0 (no transformation sequence possible). 6. Example with wordList = ["hot","dot","dog","lot","log","cog"], beginWord = "hit", endWord = "cog": Start with "hit" at level 1. Transform "hit" to "hot" at level 2. Transform "hot" to "dot" and "lot" at level 3. Transform "dot" to "dog" and "lot" to "log" at level 4. Transform "dog" and "log" to "cog" at level 5. Result: 5 (the length of the transformation sequence). 7. Time Complexity: O(M² × N) where M is the length of each word and N is the total number of words in the word list. For each word, we try all possible transformations which takes O(M²) time, and in the worst case, we might need to do this for all N words. 8. Space Complexity: O(N) for the queue and set.

#### Default Input
```
wordList = ['hot', 'dot', 'dog', 'lot', 'log', 'cog']
beginWord = hit
endWord = cog
```

#### Code
```java
public int wordLadderLength(List<String> wordList, String beginWord, String endWord) {
    Set<String> set = new HashSet<>(wordList);
    if (!set.contains(endWord)) return 0;
    Queue<String> q = new LinkedList<>();
    q.add(beginWord);
    int level = 1;
    while (!q.isEmpty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
            String curr = q.poll();
            if (curr.equals(endWord)) return level;
            char[] arr = curr.toCharArray();
            for (int j = 0; j < arr.length; j++) {
                char original = arr[j];
                for (char c = 'a'; c <= 'z'; c++) {
                    arr[j] = c;
                    String newWord = new String(arr);
                    if (set.contains(newWord)) {
                        set.remove(newWord);
                        q.add(newWord);
                    }
                }
                arr[j] = original;
            }
        }
        level++;
    }
    return 0;
}
```

### Cheapest Flight Within K Stops
#### Description
Find the cheapest flight from source to destination with at most k stops. It's like finding the cheapest route with a limit on connections. For example, with n = 4 cities, flights = [[0,1,100],[1,2,100],[2,3,100],[0,2,500]], src = 0, dst = 3, and k = 1: We can go from 0→1→2→3 with total cost 300, but this has 2 stops (cities 1 and 2), exceeding k=1. We can go 0→2→3 with cost 600 and 1 stop, which is valid. Therefore, return 600. If k=2, we could use path 0→1→2→3 with cost 300. Each city can be visited multiple times. The problem is similar to finding shortest path but with an additional constraint on the number of intermediate stops.

#### Approach
Use modified BFS tracking cost and stops. Explore paths level by level, updating minimum cost. Steps: 1. This problem asks for the cheapest price to fly from source city to destination city with at most k stops. It's a shortest path problem with an additional constraint on the number of stops. 2. Unlike standard shortest path algorithms like Dijkstra's, we need to track not only the cost but also the number of stops made so far. 3. A modified BFS approach works well for this, where we explore paths level by level (by number of stops) and update the minimum cost to reach each city. 4. Implementation details: a. Build an adjacency list representation of the flight network. b. Use a queue for BFS traversal, storing the current node, accumulated cost, and number of stops. c. Maintain a distance array to keep track of the minimum cost to reach each city. d. If a path with fewer stops or lower cost is found, update the distance and enqueue the next node. 5. Algorithm steps: a. Build an adjacency list where adj[i] contains pairs (j, cost) meaning there is a flight from i to j with the given cost. b. Initialize a distance array with infinity for all cities except the source (dist[src] = 0). c. Initialize a queue with the source city, 0 cost, and 0 stops. d. While the queue is not empty: i. Dequeue a triplet (node, cost, stops). ii. If stops > k, skip this path. iii. For each neighbor of the current node: If the new path has a lower cost than the known best cost to reach this neighbor, update the cost and enqueue the neighbor with incremented stops. e. Return the minimum cost to reach the destination or -1 if it's not possible within k stops. 6. Example with n = 4, flights = [[0,1,100],[1,2,100],[2,3,100],[0,2,500]], src = 0, dst = 3, k = 1: Start at city 0 with cost 0 and 0 stops. Explore neighbors of city 0: city 1 (cost 100, 1 stop) and city 2 (cost 500, 1 stop). From city 1: Going to city 2 would make 2 stops, exceeding k=1. From city 2: Going to city 3 costs 500+100=600 with 2 stops, exceeding k=1. No valid path found, return -1. 7. Time Complexity: O(V + E * k) where V is the number of cities, E is the number of flights, and k is the maximum number of stops. In the worst case, we might enqueue each edge up to k times. 8. Space Complexity: O(V + E) for the adjacency list, queue, and distance array.

#### Default Input
```
n = 4
flights = [[0, 1, 100], [1, 2, 100], [2, 3, 100], [0, 2, 500]]
src = 0
dst = 3
k = 1
```

#### Code
```java
public int cheapestFlight(int n, List<List<Integer>> flights, int src, int dst, int k) {
    List<List<int[]>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) {
        adj.add(new ArrayList<>());
    }
    for (List<Integer> flight : flights) {
        adj.get(flight.get(0)).add(new int[]{flight.get(1), flight.get(2)});
    }
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[src] = 0;
    Queue<int[]> q = new LinkedList<>();
    q.add(new int[]{src, 0, 0});
    while (!q.isEmpty()) {
        int[] curr = q.poll();
        int node = curr[0];
        int cost = curr[1];
        int stops = curr[2];
        if (stops > k) continue;
        for (int[] neighbor : adj.get(node)) {
            int nextNode = neighbor[0];
            int nextCost = neighbor[1];
            if (cost + nextCost < dist[nextNode] && stops <= k) {
                dist[nextNode] = cost + nextCost;
                q.add(new int[]{nextNode, dist[nextNode], stops + 1});
            }
        }
    }
    return dist[dst] == Integer.MAX_VALUE ? -1 : dist[dst];
}
```

### Articulation Points in a Graph
#### Description
Find all articulation points (critical vertices) in a graph. Removing an articulation point disconnects the graph. It's like finding critical bridges in a network. For example, with V=5 vertices and edges [[1,2],[0,2],[0,1,3,4],[2,4],[2,3]]: Vertex 2 is an articulation point because removing it would separate vertices 3 and 4 from vertices 0 and 1. No other vertex is an articulation point because their removal wouldn't disconnect the graph. Articulation points represent critical nodes in a network whose failure would break network connectivity. The solution uses DFS and tracks discovery time and lowest reachable time for each vertex - if for any adjacent vertex v of current vertex u, the lowest time of v is greater than or equal to discovery time of u, then u is an articulation point.

#### Approach
Use DFS with discovery time and low time tracking. A node is an articulation point if removing it disconnects the graph. Steps: 1. An articulation point (or cut vertex) in an undirected connected graph is a vertex whose removal increases the number of connected components in the graph. 2. These points are critical in network analysis as they represent single points of failure in a connected system. 3. The algorithm uses a modified Depth-First Search (DFS) to identify articulation points, utilizing two key concepts: a. Discovery time (tin): The time (or order) in which a node is first visited during DFS. b. Low time (low): The earliest discovery time reachable from a node via its subtree in the DFS traversal. 4. Implementation details: a. Use arrays to track visited nodes, discovery times, low times, and identified articulation points. b. The key insight is that a non-root node is an articulation point if, for any of its children, the lowest discovery time reachable from the child is greater than or equal to the discovery time of the node. c. The root of the DFS tree is an articulation point if and only if it has more than one child in the DFS tree. 5. Algorithm steps: a. Initialize visited, tin (discovery time), low, and mark arrays. Start a timer at 0. b. For each unvisited vertex, call the DFS function starting with the vertex as root. c. In the DFS function: i. Mark the current node as visited and set its discovery and low time to the current timer value. ii. For each adjacent node: If it's the parent, skip it. If it's not visited, recursively call DFS and update the current node's low time if needed. If an adjacent node is already visited, update the current node's low time if possible. iii. Check if the current node is an articulation point: If it's the root of the DFS tree and has multiple children, it's an articulation point. If it's not the root and for any child, the lowest time reachable from the child is greater than or equal to the discovery time of the current node, it's an articulation point. 6. Example with V = 5, adj = [[1,2],[0,2],[0,1,3,4],[2,4],[2,3]]: Node 2 is an articulation point because its removal would disconnect nodes 3 and 4 from nodes 0 and 1. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. We perform a single DFS traversal. 8. Space Complexity: O(V) for the various arrays used to track node properties.

#### Default Input
```
V = 5
adj = [[1, 2], [0, 2], [0, 1, 3, 4], [2, 4], [2, 3]]
```

#### Code
```java
public List<Integer> articulationPoints(int V, List<Integer>[] adj) {
    boolean[] vis = new boolean[V];
    int[] tin = new int[V];
    int[] low = new int[V];
    int[] mark = new int[V];
    int timer = 0;
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            dfsArticulation(i, -1, adj, vis, tin, low, mark, timer);
        }
    }
    List<Integer> ans = new ArrayList<>();
    for (int i = 0; i < V; i++) {
        if (mark[i] == 1) {
            ans.add(i);
        }
    }
    return ans;
}

private void dfsArticulation(int node, int parent, List<Integer>[] adj, boolean[] vis, 
                            int[] tin, int[] low, int[] mark, int timer) {
    vis[node] = true;
    tin[node] = low[node] = timer++;
    int child = 0;
    
    for (int it : adj[node]) {
        if (it == parent) continue;
        
        if (!vis[it]) {
            dfsArticulation(it, node, adj, vis, tin, low, mark, timer);
            low[node] = Math.min(low[node], low[it]);
            
            if (low[it] >= tin[node] && parent != -1) {
                mark[node] = 1;
            }
            child++;
        } else {
            low[node] = Math.min(low[node], tin[it]);
        }
    }
    
    if (child > 1 && parent == -1) {
        mark[node] = 1;
    }
}
```

### Kosaraju's Strongly Connected Components
#### Description
Find all strongly connected components (SCCs) using Kosaraju's algorithm. An SCC is a group where every vertex can reach every other vertex. It's like finding clusters in a network. For example, with V=5 vertices and edges [[1],[2],[0,3],[4],[]]: First SCC is [0,1,2] (can reach each other), second SCC is [3] alone (can't reach or be reached by others except within itself), third SCC is [4] alone. Kosaraju's algorithm works in three steps: 1) Perform DFS and store vertices in order of finish time, 2) Create transpose graph by reversing all edges, 3) Perform DFS on transpose graph using vertices in order from step 1. Each DFS tree in step 3 forms one SCC. This helps identify components where vertices can reach each other through directed paths.

#### Approach
Do DFS on original graph, store finish order. Transpose graph. Do DFS on transpose in reverse finish order. Each DFS tree is an SCC. Steps: 1. A strongly connected component (SCC) in a directed graph is a subgraph where every vertex is reachable from every other vertex within that subgraph. 2. Kosaraju's algorithm is a linear time algorithm for finding all SCCs in a directed graph using two depth-first searches. 3. The algorithm works in three main steps: a. First DFS: Perform a DFS on the original graph and store the vertices in a stack according to their finish times (topological sort-like ordering). b. Transpose the graph: Reverse all edges in the original graph. c. Second DFS: Perform another DFS on the transposed graph, starting with vertices in the order they were stored in the stack. 4. Implementation details: a. In the first DFS, we push vertices to a stack after visiting all their adjacent vertices (post-order). b. When transposing the graph, we create a new adjacency list where each edge is reversed. c. In the second DFS, we pop vertices from the stack and explore unvisited nodes in the transposed graph. Each DFS traversal forms an SCC. 5. Algorithm steps: a. Perform a DFS traversal on the original graph. After visiting all neighbors of a vertex, push it onto the stack. b. Create a transposed graph by reversing all edges. c. Perform DFS traversals on the transposed graph, starting with vertices in the order they come off the stack. Each traversal identifies one SCC. 6. Example with V = 5, adj = [[1],[2],[0,3],[4],[]]: First DFS gives stack: [4, 3, 0, 2, 1] (from bottom to top). Transposed graph: adjT[0] = [2], adjT[1] = [0], adjT[2] = [1], adjT[3] = [2], adjT[4] = [3]. Second DFS: Start with node 1: Component [1, 0, 2]. Start with node 3: Component [3]. Start with node 4: Component [4]. Result: Three SCCs: [1, 0, 2], [3], and [4]. 7. Time Complexity: O(V + E) where V is the number of vertices and E is the number of edges in the graph. We perform two DFS traversals. 8. Space Complexity: O(V + E) for the stack, visited array, and transposed adjacency list.

#### Default Input
```
V = 5
adj = [[1], [2], [0, 3], [4], []]
```

#### Code
```java
public List<List<Integer>> kosaraju(int V, List<Integer>[] adj) {
    boolean[] vis = new boolean[V];
    Stack<Integer> st = new Stack<>();
    for (int i = 0; i < V; i++) {
        if (!vis[i]) {
            dfsKosaraju(i, adj, vis, st);
        }
    }
    List<Integer>[] adjT = new List[V];
    for (int i = 0; i < V; i++) {
        adjT[i] = new ArrayList<>();
    }
    for (int i = 0; i < V; i++) {
        for (int it : adj[i]) {
            adjT[it].add(i);
        }
    }
    Arrays.fill(vis, false);
    List<List<Integer>> scc = new ArrayList<>();
    while (!st.isEmpty()) {
        int node = st.pop();
        if (!vis[node]) {
            List<Integer> component = new ArrayList<>();
            dfsKosarajuRev(node, adjT, vis, component);
            scc.add(component);
        }
    }
    return scc;
}

private void dfsKosaraju(int node, List<Integer>[] adj, boolean[] vis, Stack<Integer> st) {
    vis[node] = true;
    
    for (int it : adj[node]) {
        if (!vis[it]) {
            dfsKosaraju(it, adj, vis, st);
        }
    }
    st.push(node);
}

private void dfsKosarajuRev(int node, List<Integer>[] adj, boolean[] vis, List<Integer> component) {
    vis[node] = true;
    component.add(node);
    
    for (int it : adj[node]) {
        if (!vis[it]) {
            dfsKosarajuRev(it, adj, vis, component);
        }
    }
}
```

### Disjoint Set (Union-Find) Operations
#### Description
Implement Union-Find data structure. It tracks groups of elements and supports union (merge groups) and find (check if same group). It's like managing friend groups - you can merge groups and check if two people are in the same group. For example, given n=5 elements and operations [["union","0","1"],["union","1","2"],["find","0","2"],["find","0","3"]], we first merge elements 0 and 1 into one set, then merge element 2 into the set containing 1 (effectively merging with the set {0,1}). The subsequent find operations check if elements are in the same set: find(0,2) returns "Yes" because elements 0 and 2 are in the same set after the unions, while find(0,3) returns "No" because element 3 was never merged into the set containing 0. The solution uses path compression and union by rank optimizations to achieve near-constant time operations.

#### Approach
Use parent array to track sets. Find returns root with path compression. Union merges sets by rank. Steps: 1. A Disjoint Set (Union-Find) is a data structure that keeps track of a set of elements partitioned into a number of disjoint (non-overlapping) subsets. 2. It provides two main operations: a. Find: Determine which subset a particular element is in. This can be used to determine if two elements are in the same subset. b. Union: Join two subsets into a single subset. 3. This implementation includes two key optimizations for efficiency: a. Union by Rank: Always attach the smaller tree to the root of the larger tree to minimize the tree height. b. Path Compression: Flatten the tree structure during find operations by making every visited node point directly to the root. 4. Implementation details: a. Each element starts as a singleton set with itself as the parent. b. The rank array keeps track of the approximate height of the tree rooted at each element. c. Find operations recursively traverse parent pointers until reaching the root, compressing paths along the way. d. Union operations merge two sets based on their ranks to keep the resulting tree balanced. 5. Algorithm steps: a. Initialize each element as a separate set with itself as the parent and rank 0. b. Process queries: i. For "union" queries: Find the representatives (roots) of the two elements. If they are already in the same set, do nothing. Otherwise, attach the tree with lower rank to the root of the tree with higher rank. If ranks are equal, make one the parent and increment its rank. ii. For "find" queries: Check if two elements belong to the same set by comparing their representatives. 6. Example with n = 5, queries = [["union","0","1"],["union","1","2"],["find","0","2"],["find","0","3"]]: Initially, each element is in its own set: parent = [0,1,2,3,4], rank = [0,0,0,0,0]. Union(0,1): Merge sets containing 0 and 1. parent = [0,0,2,3,4], rank = [1,0,0,0,0]. Union(1,2): Merge sets containing 1 and 2. Since 1 is in the same set as 0, this effectively merges sets containing 0 and 2. parent = [0,0,0,3,4], rank = [1,0,0,0,0]. Find(0,2): Check if 0 and 2 are in the same set. They are, so return "Yes". Find(0,3): Check if 0 and 3 are in the same set. They are not, so return "No". 7. Time Complexity: O(α(n)) per operation, where α is the inverse Ackermann function, which grows extremely slowly. For all practical purposes, this is effectively constant time. 8. Space Complexity: O(n) for the parent and rank arrays.

#### Default Input
```
n = 5
queries = [['union', '0', '1'], ['union', '1', '2'], ['find', '0', '2'], ['find', '0', '3']]
```

#### Code
```java
public List<String> disjointSet(int n, List<List<String>> queries) {
    int[] parent = new int[n];
    int[] rank = new int[n];
    for (int i = 0; i < n; i++) {
        parent[i] = i;
    }
    List<String> result = new ArrayList<>();
    for (List<String> query : queries) {
        String operation = query.get(0);
        if (operation.equals("union")) {
            int u = Integer.parseInt(query.get(1));
            int v = Integer.parseInt(query.get(2));
            union(u, v, parent, rank);
            result.add("Union performed");
        } else if (operation.equals("find")) {
            int u = Integer.parseInt(query.get(1));
            int v = Integer.parseInt(query.get(2));
            boolean sameSet = findPar(u, parent) == findPar(v, parent);
            result.add(sameSet ? "Yes" : "No");
        }
    }
    return result;
}

private int findPar(int u, int[] parent) {
    if (u == parent[u]) return u;
    return parent[u] = findPar(parent[u], parent);
}

private void union(int u, int v, int[] parent, int[] rank) {
    u = findPar(u, parent);
    v = findPar(v, parent);
    
    if (rank[u] < rank[v]) {
        parent[u] = v;
    } else if (rank[v] < rank[u]) {
        parent[v] = u;
    } else {
        parent[v] = u;
        rank[u]++;
    }
}
```

