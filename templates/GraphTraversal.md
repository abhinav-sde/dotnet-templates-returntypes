# Graph Traversal Templates (BFS & DFS)

These are the most common patterns used for exploring graphs and grids in DSA.

## 1. BFS (Breadth-First Search)
BFS is perfect for finding the shortest path in an unweighted graph.

### Standard BFS (Adjacency List)
```cpp
void bfs(int start, vector<vector<int>>& adj, vector<bool>& visited) {
    queue<int> q;
    
    q.push(start);
    visited[start] = true;

    while(!q.empty()) {
        int node = q.front();
        q.pop();

        cout << node << " ";

        for(int neighbor : adj[node]) {
            if(!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
}
```

### BFS Returning Traversal Order
```cpp
vector<int> bfs(int start, vector<vector<int>>& adj) {
    vector<int> result;
    vector<bool> visited(adj.size(), false);
    queue<int> q;

    q.push(start);
    visited[start] = true;

    while(!q.empty()) {
        int node = q.front();
        q.pop();
        result.push_back(node);

        for(int neighbor : adj[node]) {
            if(!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
    return result;
}
```
**Return Type:** `vector<int>`

---

## 2. DFS (Depth-First Search)
DFS is commonly used for exhaustive search, topological sort, and detecting cycles.

### Standard Recursive DFS
```cpp
void dfs(int node, vector<vector<int>>& adj, vector<bool>& visited) {
    visited[node] = true;
    cout << node << " ";

    for(int neighbor : adj[node]) {
        if(!visited[neighbor]) {
            dfs(neighbor, adj, visited);
        }
    }
}
```

### DFS Returning Traversal Order
```cpp
void dfsHelper(int node, vector<vector<int>>& adj, 
               vector<bool>& visited, vector<int>& result) {
    
    visited[node] = true;
    result.push_back(node);

    for(int neighbor : adj[node]) {
        if(!visited[neighbor]) {
            dfsHelper(neighbor, adj, visited, result);
        }
    }
}

vector<int> dfs(int start, vector<vector<int>>& adj) {
    vector<bool> visited(adj.size(), false);
    vector<int> result;
    dfsHelper(start, adj, visited, result);
    return result;
}
```

---

## 3. DFS on Grid (Matrix)
Critical for problems like "Number of Islands", "Flood Fill", or finding connected components in a matrix.

```cpp
void dfs(int r, int c, vector<vector<int>>& grid,
         vector<vector<bool>>& visited) {

    int n = grid.size();
    int m = grid[0].size();

    visited[r][c] = true;

    // Direction vectors for 4-directional move
    int dr[4] = {-1, 1, 0, 0};
    int dc[4] = {0, 0, -1, 1};

    for(int i = 0; i < 4; i++) {
        int nr = r + dr[i];
        int nc = c + dc[i];

        if(nr >= 0 && nc >= 0 && nr < n && nc < m
           && !visited[nr][nc]
           && grid[nr][nc] == 1) { // grid[nr][nc] == 1 signifies valid path/island
            dfs(nr, nc, grid, visited);
        }
    }
}
```
