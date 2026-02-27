# 🕸️ Graphs - Complete Guide

## Overview

**Graph** is a non-linear data structure with nodes (vertices) connected by edges.

**Key Components:**

- **Vertices (V):** Nodes
- **Edges (E):** Connections between nodes

---

## 📚 Types of Graphs

### 1. Directed Graph (Digraph)

Edges have direction (A → B)

### 2. Undirected Graph

Edges have no direction (A — B)

### 3. Weighted Graph

Edges have weights/costs

### 4. Cyclic Graph

Contains at least one cycle

### 5. Acyclic Graph

No cycles (DAG - Directed Acyclic Graph)

---

## Graph Representations

### 1. Adjacency Matrix ⭐⭐⭐⭐

**2D array:** `matrix[i][j] = 1` if edge exists

```cpp
class GraphMatrix {
private:
    int V;  // Number of vertices
    vector<vector<int>> adjMatrix;

public:
    GraphMatrix(int vertices) : V(vertices) {
        adjMatrix.resize(V, vector<int>(V, 0));
    }

    void addEdge(int u, int v) {
        adjMatrix[u][v] = 1;
        adjMatrix[v][u] = 1;  // For undirected
    }

    void display() {
        for (int i = 0; i < V; i++) {
            for (int j = 0; j < V; j++) {
                cout << adjMatrix[i][j] << " ";
            }
            cout << endl;
        }
    }
};
```

**Space Complexity:** O(V²)  
**Edge lookup:** O(1)  
**Good for:** Dense graphs

---

### 2. Adjacency List ⭐⭐⭐⭐⭐

**Array of lists:** Each index stores list of neighbors

```cpp
class GraphList {
private:
    int V;
    vector<vector<int>> adjList;

public:
    GraphList(int vertices) : V(vertices) {
        adjList.resize(V);
    }

    void addEdge(int u, int v) {
        adjList[u].push_back(v);
        adjList[v].push_back(u);  // For undirected
    }

    void display() {
        for (int i = 0; i < V; i++) {
            cout << i << " -> ";
            for (int neighbor : adjList[i]) {
                cout << neighbor << " ";
            }
            cout << endl;
        }
    }

    vector<vector<int>>& getAdjList() {
        return adjList;
    }
};
```

**Space Complexity:** O(V + E)  
**Edge lookup:** O(degree)  
**Good for:** Sparse graphs (most common)

---

## Graph Traversals

### 1. Breadth-First Search (BFS) ⭐⭐⭐⭐⭐

**Level-by-level traversal using queue**

```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

void BFS(vector<vector<int>>& adj, int start) {
    int V = adj.size();
    vector<bool> visited(V, false);
    queue<int> q;

    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        cout << node << " ";

        // Visit all neighbors
        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}

int main() {
    int V = 5;
    vector<vector<int>> adj(V);

    adj[0].push_back(1);
    adj[0].push_back(2);
    adj[1].push_back(3);
    adj[2].push_back(4);

    BFS(adj, 0);  // Output: 0 1 2 3 4

    return 0;
}
```

**Time Complexity:** O(V + E)  
**Space Complexity:** O(V)

**Use Cases:**

- Shortest path (unweighted)
- Level order traversal
- Connected components

---

### 2. Depth-First Search (DFS) ⭐⭐⭐⭐⭐

**Goes deep before backtracking**

**Recursive:**

```cpp
void DFS(vector<vector<int>>& adj, int node, vector<bool>& visited) {
    visited[node] = true;
    cout << node << " ";

    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            DFS(adj, neighbor, visited);
        }
    }
}

void DFSWrapper(vector<vector<int>>& adj, int start) {
    int V = adj.size();
    vector<bool> visited(V, false);
    DFS(adj, start, visited);
}
```

**Iterative (using stack):**

```cpp
void DFSIterative(vector<vector<int>>& adj, int start) {
    int V = adj.size();
    vector<bool> visited(V, false);
    stack<int> st;

    st.push(start);

    while (!st.empty()) {
        int node = st.top();
        st.pop();

        if (!visited[node]) {
            visited[node] = true;
            cout << node << " ";

            // Push neighbors
            for (int neighbor : adj[node]) {
                if (!visited[neighbor]) {
                    st.push(neighbor);
                }
            }
        }
    }
}
```

**Time Complexity:** O(V + E)  
**Space Complexity:** O(V)

**Use Cases:**

- Detect cycle
- Topological sort
- Connected components
- Path finding

---

## Classic Problems

### 1. Detect Cycle in Undirected Graph ⭐⭐⭐⭐⭐

**Using DFS:**

```cpp
bool hasCycleDFS(vector<vector<int>>& adj, int node, int parent, vector<bool>& visited) {
    visited[node] = true;

    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            if (hasCycleDFS(adj, neighbor, node, visited)) {
                return true;
            }
        } else if (neighbor != parent) {
            return true;  // Back edge found
        }
    }

    return false;
}

bool hasCycle(vector<vector<int>>& adj) {
    int V = adj.size();
    vector<bool> visited(V, false);

    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            if (hasCycleDFS(adj, i, -1, visited)) {
                return true;
            }
        }
    }

    return false;
}
```

---

### 2. Detect Cycle in Directed Graph ⭐⭐⭐⭐⭐

**Using DFS with recursion stack:**

```python
def hasCycleDirected(adj):
    V = len(adj)
    visited = [False] * V
    recStack = [False] * V

    def dfs(node):
        visited[node] = True
        recStack[node] = True

        for neighbor in adj[node]:
            if not visited[neighbor]:
                if dfs(neighbor):
                    return True
            elif recStack[neighbor]:
                return True

        recStack[node] = False
        return False

    for i in range(V):
        if not visited[i]:
            if dfs(i):
                return True

    return False
```

---

### 3. Topological Sort (DAG) ⭐⭐⭐⭐⭐

**Kahn's Algorithm (BFS):**

```cpp
vector<int> topologicalSort(vector<vector<int>>& adj) {
    int V = adj.size();
    vector<int> indegree(V, 0);

    // Calculate indegrees
    for (int u = 0; u < V; u++) {
        for (int v : adj[u]) {
            indegree[v]++;
        }
    }

    // Queue with 0 indegree
    queue<int> q;
    for (int i = 0; i < V; i++) {
        if (indegree[i] == 0) {
            q.push(i);
        }
    }

    vector<int> result;

    while (!q.empty()) {
        int node = q.front();
        q.pop();
        result.push_back(node);

        // Reduce indegree of neighbors
        for (int neighbor : adj[node]) {
            indegree[neighbor]--;
            if (indegree[neighbor] == 0) {
                q.push(neighbor);
            }
        }
    }

    // Check for cycle
    if (result.size() != V) {
        return {};  // Cycle exists
    }

    return result;
}
```

**DFS-based:**

```cpp
void topSortDFS(vector<vector<int>>& adj, int node, vector<bool>& visited, stack<int>& st) {
    visited[node] = true;

    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            topSortDFS(adj, neighbor, visited, st);
        }
    }

    st.push(node);
}

vector<int> topologicalSortDFS(vector<vector<int>>& adj) {
    int V = adj.size();
    vector<bool> visited(V, false);
    stack<int> st;

    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            topSortDFS(adj, i, visited, st);
        }
    }

    vector<int> result;
    while (!st.empty()) {
        result.push_back(st.top());
        st.pop();
    }

    return result;
}
```

---

### 4. Number of Connected Components ⭐⭐⭐⭐⭐

```cpp
void dfsComponent(vector<vector<int>>& adj, int node, vector<bool>& visited) {
    visited[node] = true;

    for (int neighbor : adj[node]) {
        if (!visited[neighbor]) {
            dfsComponent(adj, neighbor, visited);
        }
    }
}

int countComponents(vector<vector<int>>& adj) {
    int V = adj.size();
    vector<bool> visited(V, false);
    int count = 0;

    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            dfsComponent(adj, i, visited);
            count++;
        }
    }

    return count;
}
```

---

### 5. Is Graph Bipartite? ⭐⭐⭐⭐⭐

**Color with 2 colors, no adjacent same color**

```java
public boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];
    Arrays.fill(color, -1);

    for (int i = 0; i < n; i++) {
        if (color[i] == -1) {
            if (!bfsColor(graph, i, color)) {
                return false;
            }
        }
    }

    return true;
}

private boolean bfsColor(int[][] graph, int start, int[] color) {
    Queue<Integer> queue = new LinkedList<>();
    queue.offer(start);
    color[start] = 0;

    while (!queue.isEmpty()) {
        int node = queue.poll();

        for (int neighbor : graph[node]) {
            if (color[neighbor] == -1) {
                color[neighbor] = 1 - color[node];
                queue.offer(neighbor);
            } else if (color[neighbor] == color[node]) {
                return false;
            }
        }
    }

    return true;
}
```

---

### 6. Shortest Path in Unweighted Graph ⭐⭐⭐⭐⭐

**Using BFS:**

```cpp
vector<int> shortestPath(vector<vector<int>>& adj, int start, int target) {
    int V = adj.size();
    vector<bool> visited(V, false);
    vector<int> parent(V, -1);
    queue<int> q;

    visited[start] = true;
    q.push(start);

    while (!q.empty()) {
        int node = q.front();
        q.pop();

        if (node == target) break;

        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                parent[neighbor] = node;
                q.push(neighbor);
            }
        }
    }

    // Reconstruct path
    vector<int> path;
    int curr = target;

    while (curr != -1) {
        path.push_back(curr);
        curr = parent[curr];
    }

    reverse(path.begin(), path.end());
    return path;
}
```

---

### 7. Clone Graph ⭐⭐⭐⭐⭐

```python
def cloneGraph(node):
    if not node:
        return None

    clones = {}

    def dfs(node):
        if node in clones:
            return clones[node]

        clone = Node(node.val)
        clones[node] = clone

        for neighbor in node.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)
```

---

## TCS NQT Problems

### Problem 1: Course Schedule (Detect Cycle) ⭐⭐⭐⭐⭐

```cpp
bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> adj(numCourses);
    vector<int> indegree(numCourses, 0);

    // Build graph
    for (auto& edge : prerequisites) {
        adj[edge[1]].push_back(edge[0]);
        indegree[edge[0]]++;
    }

    queue<int> q;
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) {
            q.push(i);
        }
    }

    int count = 0;

    while (!q.empty()) {
        int course = q.front();
        q.pop();
        count++;

        for (int next : adj[course]) {
            indegree[next]--;
            if (indegree[next] == 0) {
                q.push(next);
            }
        }
    }

    return count == numCourses;
}
```

---

### Problem 2: Number of Islands ⭐⭐⭐⭐⭐

```cpp
void dfsIsland(vector<vector<char>>& grid, int i, int j) {
    if (i < 0 || i >= grid.size() || j < 0 || j >= grid[0].size() ||
        grid[i][j] == '0') {
        return;
    }

    grid[i][j] = '0';  // Mark visited

    // Visit 4 directions
    dfsIsland(grid, i+1, j);
    dfsIsland(grid, i-1, j);
    dfsIsland(grid, i, j+1);
    dfsIsland(grid, i, j-1);
}

int numIslands(vector<vector<char>>& grid) {
    int count = 0;

    for (int i = 0; i < grid.size(); i++) {
        for (int j = 0; j < grid[0].size(); j++) {
            if (grid[i][j] == '1') {
                dfsIsland(grid, i, j);
                count++;
            }
        }
    }

    return count;
}
```

---

### Problem 3: All Paths from Source to Target ⭐⭐⭐⭐

```python
def allPathsSourceTarget(graph):
    result = []
    target = len(graph) - 1

    def dfs(node, path):
        if node == target:
            result.append(path[:])
            return

        for neighbor in graph[node]:
            path.append(neighbor)
            dfs(neighbor, path)
            path.pop()

    dfs(0, [0])
    return result
```

---

## Weighted Graphs (Preview)

### Dijkstra's Algorithm (Shortest Path)

**Time:** O((V + E) log V)

### Bellman-Ford Algorithm

**Time:** O(V × E), handles negative weights

### Floyd-Warshall Algorithm

**Time:** O(V³), all pairs shortest path

## Advanced Graph Concepts

### 1. Minimum Spanning Tree (MST)

```cpp
// Kruskal's Algorithm using Union-Find
class UnionFind {
public:
    vector<int> parent, rank;

    UnionFind(int n) {
        parent.resize(n);
        rank.resize(n, 0);
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);  // Path compression
        }
        return parent[x];
    }

    bool unite(int x, int y) {
        int px = find(x), py = find(y);
        if (px == py) return false;

        if (rank[px] < rank[py]) swap(px, py);
        parent[py] = px;
        if (rank[px] == rank[py]) rank[px]++;

        return true;
    }
};

int kruskalMST(int n, vector<tuple<int,int,int>>& edges) {
    sort(edges.begin(), edges.end());
    UnionFind uf(n);
    int mstCost = 0, edgeCount = 0;

    for (auto [w, u, v] : edges) {
        if (uf.unite(u, v)) {
            mstCost += w;
            edgeCount++;
            if (edgeCount == n-1) break;
        }
    }

    return edgeCount == n-1 ? mstCost : -1;
}
```

### 2. Topological Sorting

```cpp
void topologicalSort(int n, vector<vector<int>>& adj) {
    vector<int> indegree(n, 0);

    for (int i = 0; i < n; i++) {
        for (int v : adj[i]) {
            indegree[v]++;
        }
    }

    queue<int> q;
    for (int i = 0; i < n; i++) {
        if (indegree[i] == 0) q.push(i);
    }

    vector<int> result;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        result.push_back(u);

        for (int v : adj[u]) {
            indegree[v]--;
            if (indegree[v] == 0) q.push(v);
        }
    }
}
```

### 3. Strongly Connected Components (Tarjan's Algorithm)

```cpp
class SCC {
public:
    int n, timer = 0, sccCount = 0;
    vector<vector<int>> adj, radj;
    vector<bool> visited;
    vector<int> order, comp;

    void dfs1(int v) {
        visited[v] = true;
        for (int u : adj[v]) {
            if (!visited[u]) dfs1(u);
        }
        order.push_back(v);
    }

    void dfs2(int v, int c) {
        comp[v] = c;
        for (int u : radj[v]) {
            if (comp[u] == -1) dfs2(u, c);
        }
    }

    int tarjanSCC() {
        visited.assign(n, false);
        for (int i = 0; i < n; i++) {
            if (!visited[i]) dfs1(i);
        }

        comp.assign(n, -1);
        reverse(order.begin(), order.end());
        for (int v : order) {
            if (comp[v] == -1) {
                dfs2(v, sccCount++);
            }
        }

        return sccCount;
    }
};
```

### 4. Graph Bipartiteness & Coloring

```cpp
bool isBipartite(int n, vector<vector<int>>& adj) {
    vector<int> color(n, -1);

    for (int i = 0; i < n; i++) {
        if (color[i] == -1) {
            queue<int> q;
            q.push(i);
            color[i] = 0;

            while (!q.empty()) {
                int u = q.front();
                q.pop();

                for (int v : adj[u]) {
                    if (color[v] == -1) {
                        color[v] = 1 - color[u];
                        q.push(v);
                    } else if (color[v] == color[u]) {
                        return false;
                    }
                }
            }
        }
    }

    return true;
}
```

---

## 20 Practice Problems with Solutions

### **Level 1: Basic (Problems 1-5)**

#### Problem 1: Number of Connected Components ⭐⭐⭐⭐

```cpp
int countComponents(int n, vector<pair<int,int>>& edges) {
    vector<vector<int>> adj(n);
    for (auto [u, v] : edges) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    vector<bool> visited(n, false);
    int count = 0;

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            count++;
            queue<int> q;
            q.push(i);
            visited[i] = true;

            while (!q.empty()) {
                int u = q.front();
                q.pop();
                for (int v : adj[u]) {
                    if (!visited[v]) {
                        visited[v] = true;
                        q.push(v);
                    }
                }
            }
        }
    }

    return count;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 2: Detect Cycle in Undirected Graph ⭐⭐⭐⭐⭐

```cpp
bool hasCycle(int n, vector<vector<int>>& adj) {
    vector<bool> visited(n, false);

    function<bool(int, int)> dfs = [&](int u, int parent) -> bool {
        visited[u] = true;

        for (int v : adj[u]) {
            if (!visited[v]) {
                if (dfs(v, u)) return true;
            } else if (v != parent) {
                return true;
            }
        }

        return false;
    };

    for (int i = 0; i < n; i++) {
        if (!visited[i] && dfs(i, -1)) {
            return true;
        }
    }

    return false;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 3: Graph Valid Tree ⭐⭐⭐⭐

```cpp
bool validTree(int n, vector<vector<int>>& edges) {
    // Tree: n-1 edges and no cycles
    if (edges.size() != n-1) return false;

    vector<vector<int>> adj(n);
    for (auto& e : edges) {
        adj[e[0]].push_back(e[1]);
        adj[e[1]].push_back(e[0]);
    }

    vector<bool> visited(n, false);
    queue<int> q;
    q.push(0);
    visited[0] = true;
    int count = 1;

    while (!q.empty()) {
        int u = q.front();
        q.pop();

        for (int v : adj[u]) {
            if (!visited[v]) {
                visited[v] = true;
                q.push(v);
                count++;
            }
        }
    }

    return count == n;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 4: Shortest Path in Unweighted Graph ⭐⭐⭐⭐

```cpp
vector<int> shortestPath(int n, vector<vector<int>>& graph, int start) {
    vector<int> dist(n, -1);
    queue<int> q;

    dist[start] = 0;
    q.push(start);

    while (!q.empty()) {
        int u = q.front();
        q.pop();

        for (int v : graph[u]) {
            if (dist[v] == -1) {
                dist[v] = dist[u] + 1;
                q.push(v);
            }
        }
    }

    return dist;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 5: Graph Bipartite Check ⭐⭐⭐⭐⭐

```cpp
bool isBipartite(int n, vector<vector<int>>& adj) {
    vector<int> color(n, -1);

    for (int i = 0; i < n; i++) {
        if (color[i] != -1) continue;

        queue<int> q;
        q.push(i);
        color[i] = 0;

        while (!q.empty()) {
            int u = q.front();
            q.pop();

            for (int v : adj[u]) {
                if (color[v] == -1) {
                    color[v] = 1 - color[u];
                    q.push(v);
                } else if (color[v] == color[u]) {
                    return false;
                }
            }
        }
    }

    return true;
}

// Time: O(V+E), Space: O(V)
```

---

### **Level 2: Intermediate (Problems 6-13)**

#### Problem 6: Dijkstra's Shortest Path ⭐⭐⭐⭐⭐

```cpp
vector<int> dijkstra(int n, vector<vector<pair<int,int>>>& adj, int start) {
    vector<int> dist(n, INT_MAX);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

    dist[start] = 0;
    pq.push({0, start});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();

        if (d > dist[u]) continue;

        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    return dist;
}

// Time: O((V+E) log V), Space: O(V)
```

---

#### Problem 7: Topological Sorting (DFS) ⭐⭐⭐⭐⭐

```cpp
vector<int> topologicalSort(int n, vector<vector<int>>& adj) {
    vector<bool> visited(n, false);
    vector<int> result;

    function<void(int)> dfs = [&](int u) {
        visited[u] = true;
        for (int v : adj[u]) {
            if (!visited[v]) {
                dfs(v);
            }
        }
        result.push_back(u);
    };

    for (int i = 0; i < n; i++) {
        if (!visited[i]) dfs(i);
    }

    reverse(result.begin(), result.end());
    return result;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 8: Course Schedule (Cycle Detection) ⭐⭐⭐⭐⭐

```cpp
bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<vector<int>> adj(numCourses);
    vector<int> indegree(numCourses, 0);

    for (auto& p : prerequisites) {
        adj[p[1]].push_back(p[0]);
        indegree[p[0]]++;
    }

    queue<int> q;
    for (int i = 0; i < numCourses; i++) {
        if (indegree[i] == 0) q.push(i);
    }

    int count = 0;
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        count++;

        for (int v : adj[u]) {
            indegree[v]--;
            if (indegree[v] == 0) q.push(v);
        }
    }

    return count == numCourses;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 9: Kruskal's MST ⭐⭐⭐⭐⭐

```cpp
int kruskalMST(int n, vector<tuple<int,int,int>>& edges) {
    sort(edges.begin(), edges.end());
    vector<int> parent(n);
    iota(parent.begin(), parent.end(), 0);

    function<int(int)> find = [&](int x) {
        return parent[x] == x ? x : parent[x] = find(parent[x]);
    };

    int cost = 0, edgeCount = 0;
    for (auto [w, u, v] : edges) {
        int pu = find(u), pv = find(v);
        if (pu != pv) {
            parent[pu] = pv;
            cost += w;
            edgeCount++;
            if (edgeCount == n-1) break;
        }
    }

    return edgeCount == n-1 ? cost : -1;
}

// Time: O(E log E), Space: O(V)
```

---

#### Problem 10: Prim's MST ⭐⭐⭐⭐⭐

```cpp
int primMST(int n, vector<vector<pair<int,int>>>& adj) {
    vector<bool> visited(n, false);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

    pq.push({0, 0});
    int cost = 0, edgeCount = 0;

    while (!pq.empty() && edgeCount < n) {
        auto [w, u] = pq.top();
        pq.pop();

        if (visited[u]) continue;
        visited[u] = true;
        cost += w;
        edgeCount++;

        for (auto [v, weight] : adj[u]) {
            if (!visited[v]) {
                pq.push({weight, v});
            }
        }
    }

    return edgeCount == n ? cost : -1;
}

// Time: O(E log V), Space: O(V)
```

---

#### Problem 11: Detect Cycle in Directed Graph ⭐⭐⭐⭐⭐

```cpp
bool hasCycleDag(int n, vector<vector<int>>& adj) {
    vector<int> state(n, 0);  // 0: unvisited, 1: visiting, 2: visited

    function<bool(int)> dfs = [&](int u) -> bool {
        state[u] = 1;

        for (int v : adj[u]) {
            if (state[v] == 1) return true;  // Back edge
            if (state[v] == 0 && dfs(v)) return true;
        }

        state[u] = 2;
        return false;
    };

    for (int i = 0; i < n; i++) {
        if (state[i] == 0 && dfs(i)) return true;
    }

    return false;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 12: Alien Dictionary (Topological Sort) ⭐⭐⭐⭐⭐

```cpp
string alienOrder(vector<string>& words) {
    map<char, set<char>> adj;
    map<char, int> indegree;

    for (auto& w : words) {
        for (char c : w) {
            indegree[c] = 0;
        }
    }

    for (int i = 0; i < words.size()-1; i++) {
        string w1 = words[i], w2 = words[i+1];
        int minLen = min(w1.length(), w2.length());

        for (int j = 0; j < minLen; j++) {
            if (w1[j] != w2[j]) {
                if (!adj[w1[j]].count(w2[j])) {
                    adj[w1[j]].insert(w2[j]);
                    indegree[w2[j]]++;
                }
                break;
            }
        }
    }

    queue<char> q;
    for (auto& p : indegree) {
        if (p.second == 0) q.push(p.first);
    }

    string result;
    while (!q.empty()) {
        char u = q.front();
        q.pop();
        result += u;

        for (char v : adj[u]) {
            indegree[v]--;
            if (indegree[v] == 0) q.push(v);
        }
    }

    return result.length() == indegree.size() ? result : "";
}

// Time: O(N*L + E), Space: O(1) for 26 chars
```

---

#### Problem 13: Strongly Connected Components ⭐⭐⭐⭐⭐

```cpp
int countSCC(int n, vector<vector<int>>& adj) {
    vector<bool> visited(n, false);
    stack<int> st;

    function<void(int)> dfs1 = [&](int u) {
        visited[u] = true;
        for (int v : adj[u]) {
            if (!visited[v]) dfs1(v);
        }
        st.push(u);
    };

    for (int i = 0; i < n; i++) {
        if (!visited[i]) dfs1(i);
    }

    // Create reverse graph
    vector<vector<int>> radj(n);
    for (int u = 0; u < n; u++) {
        for (int v : adj[u]) {
            radj[v].push_back(u);
        }
    }

    visited.assign(n, false);
    int sccCount = 0;

    function<void(int)> dfs2 = [&](int u) {
        visited[u] = true;
        for (int v : radj[u]) {
            if (!visited[v]) dfs2(v);
        }
    };

    while (!st.empty()) {
        int u = st.top();
        st.pop();

        if (!visited[u]) {
            dfs2(u);
            sccCount++;
        }
    }

    return sccCount;
}

// Time: O(V+E), Space: O(V)
```

---

### **Level 3: Advanced (Problems 14-20)**

#### Problem 14: Word Ladder (BFS) ⭐⭐⭐⭐⭐

```cpp
int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
    unordered_set<string> words(wordList.begin(), wordList.end());
    if (!words.count(endWord)) return 0;

    queue<pair<string, int>> q;
    q.push({beginWord, 1});

    while (!q.empty()) {
        auto [word, depth] = q.front();
        q.pop();

        if (word == endWord) return depth;

        for (int i = 0; i < word.length(); i++) {
            for (char c = 'a'; c <= 'z'; c++) {
                if (c == word[i]) continue;

                string newWord = word;
                newWord[i] = c;

                if (words.count(newWord)) {
                    q.push({newWord, depth + 1});
                    words.erase(newWord);
                }
            }
        }
    }

    return 0;
}

// Time: O(N * L * 26), Space: O(N)
```

---

#### Problem 15: Floyd-Warshall All Pairs Shortest Path ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> floydWarshall(int n, vector<vector<int>>& graph) {
    vector<vector<int>> dist = graph;

    for (int k = 0; k < n; k++) {
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                if (dist[i][k] != INT_MAX && dist[k][j] != INT_MAX) {
                    dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
                }
            }
        }
    }

    return dist;
}

// Time: O(V³), Space: O(V²)
```

---

#### Problem 16: Bellman-Ford (Negative Weights) ⭐⭐⭐⭐⭐

```cpp
vector<int> bellmanFord(int n, vector<tuple<int,int,int>>& edges, int start) {
    vector<int> dist(n, INT_MAX);
    dist[start] = 0;

    for (int i = 0; i < n-1; i++) {
        for (auto [u, v, w] : edges) {
            if (dist[u] != INT_MAX && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }

    // Check for negative cycle
    for (auto [u, v, w] : edges) {
        if (dist[u] != INT_MAX && dist[u] + w < dist[v]) {
            return {};  // Negative cycle exists
        }
    }

    return dist;
}

// Time: O(V*E), Space: O(V)
```

---

#### Problem 17: Network Delay Time (Dijkstra) ⭐⭐⭐⭐⭐

```cpp
int networkDelayTime(vector<vector<int>>& times, int n, int k) {
    vector<vector<pair<int,int>>> adj(n+1);
    for (auto& t : times) {
        adj[t[0]].push_back({t[1], t[2]});
    }

    vector<int> dist(n+1, INT_MAX);
    priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;

    dist[k] = 0;
    pq.push({0, k});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();

        if (d > dist[u]) continue;

        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    int maxDist = 0;
    for (int i = 1; i <= n; i++) {
        if (dist[i] == INT_MAX) return -1;
        maxDist = max(maxDist, dist[i]);
    }

    return maxDist;
}

// Time: O((V+E) log V), Space: O(V)
```

---

#### Problem 18: Critical Connections (Bridges) ⭐⭐⭐⭐⭐

```cpp
vector<vector<int>> criticalConnections(int n, vector<vector<int>>& conn) {
    vector<vector<int>> adj(n);
    for (auto& c : conn) {
        adj[c[0]].push_back(c[1]);
        adj[c[1]].push_back(c[0]);
    }

    vector<int> disc(n, -1), low(n, -1), parent(n, -1);
    int timer = 0;
    vector<vector<int>> bridges;

    function<void(int)> dfs = [&](int u) {
        disc[u] = low[u] = timer++;

        for (int v : adj[u]) {
            if (disc[v] == -1) {
                parent[v] = u;
                dfs(v);
                low[u] = min(low[u], low[v]);

                if (low[v] > disc[u]) {
                    bridges.push_back({u, v});
                }
            } else if (v != parent[u]) {
                low[u] = min(low[u], disc[v]);
            }
        }
    };

    for (int i = 0; i < n; i++) {
        if (disc[i] == -1) dfs(i);
    }

    return bridges;
}

// Time: O(V+E), Space: O(V)
```

---

#### Problem 19: Accounts Merge (Union-Find) ⭐⭐⭐⭐⭐

```cpp
vector<vector<string>> accountsMerge(vector<vector<string>>& accounts) {
    map<string, string> emailOwner;
    map<string, string> parent;

    function<string(string)> find = [&](string x) {
        if (parent.find(x) == parent.end()) {
            parent[x] = x;
        }
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    };

    auto unite = [&](string x, string y) {
        x = find(x);
        y = find(y);
        if (x != y) {
            parent[x] = y;
        }
    };

    for (auto& account : accounts) {
        string owner = account[0];
        for (int i = 1; i < account.size(); i++) {
            if (emailOwner.find(account[i]) == emailOwner.end()) {
                emailOwner[account[i]] = owner;
            }
            unite(account[1], account[i]);
        }
    }

    map<string, set<string>> emailGroups;
    for (auto& [email, owner] : emailOwner) {
        emailGroups[find(email)].insert(email);
    }

    vector<vector<string>> result;
    for (auto& [root, emails] : emailGroups) {
        vector<string> account(emails.begin(), emails.end());
        account.insert(account.begin(), emailOwner[root]);
        result.push_back(account);
    }

    return result;
}

// Time: O(N * K log N), Space: O(N * K)
```

---

#### Problem 20: Number of Islands II (Union-Find) ⭐⭐⭐⭐⭐

```cpp
vector<int> numIslands2(int m, int n, vector<vector<int>>& positions) {
    vector<int> parent(m * n, -1);
    vector<vector<int>> grid(m, vector<int>(n, 0));
    vector<int> result;
    int count = 0;

    function<int(int)> find = [&](int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]);
        }
        return parent[x];
    };

    auto unite = [&](int x, int y) {
        int px = find(x), py = find(y);
        if (px != py) {
            parent[px] = py;
            count--;
        }
    };

    for (auto& pos : positions) {
        int r = pos[0], c = pos[1];
        int idx = r * n + c;

        if (grid[r][c] == 0) {
            grid[r][c] = 1;
            parent[idx] = idx;
            count++;

            vector<pair<int,int>> dirs = {{-1,0}, {1,0}, {0,-1}, {0,1}};
            for (auto [dr, dc] : dirs) {
                int nr = r + dr, nc = c + dc;
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && grid[nr][nc] == 1) {
                    int nidx = nr * n + nc;
                    unite(idx, nidx);
                }
            }
        }

        result.push_back(count);
    }

    return result;
}

// Time: O(K * α(N)), Space: O(M*N)
```

---

## BFS vs DFS

| Feature         | BFS              | DFS             |
| --------------- | ---------------- | --------------- |
| Data Structure  | Queue            | Stack/Recursion |
| Memory          | More             | Less            |
| Shortest Path   | Yes (unweighted) | No              |
| Cycle Detection | Yes              | Yes             |
| Complexity      | O(V + E)         | O(V + E)        |

---

## 💡 TCS NQT Tips

1. **Adjacency list** preferred for most problems
2. **BFS** for shortest path (unweighted)
3. **DFS** for cycle detection, topological sort
4. **Visited array** prevents infinite loops
5. **Disconnected graphs** need loop over all vertices
6. **Practice problems:** BFS, DFS, cycle detection, topological sort
7. **Common mistakes:** Not handling disconnected components

---

## Graph Properties

```
Vertices (V): Number of nodes
Edges (E): Number of connections

Dense graph: E ≈ V²
Sparse graph: E ≈ V

Complete graph: E = V(V-1)/2 (undirected)
```

---

## Complexity Summary

| Operation     | Adj Matrix | Adj List |
| ------------- | ---------- | -------- |
| Add vertex    | O(V²)      | O(1)     |
| Add edge      | O(1)       | O(1)     |
| Remove vertex | O(V²)      | O(E)     |
| Remove edge   | O(1)       | O(V)     |
| Query edge    | O(1)       | O(V)     |
| Space         | O(V²)      | O(V+E)   |

---

**Master graphs for network problems!** 🕸️
