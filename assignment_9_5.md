# Assignment 45: Graph Representation using Adjacency List and Perform BFS & DFS

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

class Graph {
    int V;
    vector<vector<int>> adj;
    vector<bool> visited;

    void DFSUtil(int node) {
        visited[node] = true;
        cout << node << " ";
        for (int v : adj[node]) {
            if (!visited[v]) DFSUtil(v);
        }
    }

public:
    Graph(int v): V(v) {
        adj.resize(V);
        visited.resize(V, false);
    }

    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    void BFS(int start) {
        fill(visited.begin(), visited.end(), false);
        queue<int> q;
        q.push(start);
        visited[start] = true;
        cout << "BFS Traversal: ";
        while (!q.empty()) {
            int u = q.front(); q.pop();
            cout << u << " ";
            for (int v : adj[u]) {
                if (!visited[v]) {
                    visited[v] = true;
                    q.push(v);
                }
            }
        }
        cout << "\n";
    }

    void DFS(int start) {
        fill(visited.begin(), visited.end(), false);
        cout << "DFS Traversal: ";
        DFSUtil(start);
        cout << "\n";
    }
};

int main() {
    int V, E, u, v, start;
    cout << "Enter number of vertices: ";
    cin >> V;
    Graph g(V);
    cout << "Enter number of edges: ";
    cin >> E;
    for (int i = 0; i < E; i++) {
        cout << "Enter edge (u v): ";
        cin >> u >> v;
        g.addEdge(u, v);
    }
    cout << "Enter start vertex: ";
    cin >> start;
    g.BFS(start);
    g.DFS(start);
    return 0;
}
```

## Sample Output
```
Enter number of vertices: 5
Enter number of edges: 4
Enter edge (u v): 0 1
Enter edge (u v): 0 2
Enter edge (u v): 1 3
Enter edge (u v): 2 4
Enter start vertex: 0
BFS Traversal: 0 1 2 3 4
DFS Traversal: 0 1 3 2 4
```

## Pseudocode
- Represent graph using adjacency list (vector of vectors).  
- BFS → use queue.  
- DFS → recursive traversal.  
- Use visited array to avoid cycles.
