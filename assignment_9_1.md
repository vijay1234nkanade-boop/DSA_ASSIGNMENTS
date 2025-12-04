# Assignment 41: Graph Representation using Adjacency Matrix and Perform BFS & DFS

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

class Graph {
    int V;
    vector<vector<int>> adjMatrix;
    vector<bool> visited;

public:
    Graph(int v) {
        V = v;
        adjMatrix = vector<vector<int>>(V, vector<int>(V, 0));
        visited.resize(V, false);
    }

    void addEdge(int u, int v) {
        adjMatrix[u][v] = 1;
        adjMatrix[v][u] = 1;
    }

    void displayMatrix() {
        cout << "Adjacency Matrix:\n";
        for (int i = 0; i < V; i++) {
            for (int j = 0; j < V; j++)
                cout << adjMatrix[i][j] << " ";
            cout << "\n";
        }
    }

    void BFS(int start) {
        fill(visited.begin(), visited.end(), false);
        queue<int> q;
        visited[start] = true;
        q.push(start);
        cout << "BFS Traversal: ";
        while (!q.empty()) {
            int node = q.front();
            q.pop();
            cout << node << " ";
            for (int i = 0; i < V; i++) {
                if (adjMatrix[node][i] && !visited[i]) {
                    visited[i] = true;
                    q.push(i);
                }
            }
        }
        cout << "\n";
    }

    void DFSUtil(int node) {
        visited[node] = true;
        cout << node << " ";
        for (int i = 0; i < V; i++) {
            if (adjMatrix[node][i] && !visited[i])
                DFSUtil(i);
        }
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
    g.displayMatrix();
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
Adjacency Matrix:
0 1 1 0 0
1 0 0 1 0
1 0 0 0 1
0 1 0 0 0
0 0 1 0 0
Enter start vertex: 0
BFS Traversal: 0 1 2 3 4
DFS Traversal: 0 1 3 2 4
```

## Pseudocode
- Take input for vertices and edges.
- Represent graph using adjacency matrix.
- Perform BFS using queue.
- Perform DFS recursively using visited array.
