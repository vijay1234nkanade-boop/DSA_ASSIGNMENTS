# Assignment 47: Dijkstra’s Algorithm Using Adjacency Matrix

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <limits>
using namespace std;

class Graph {
    int V;
    vector<vector<int>> adj;

public:
    Graph(int v): V(v), adj(v, vector<int>(v, 0)) {}

    void addEdge(int u, int v, int w) {
        adj[u][v] = w;
        adj[v][u] = w;
    }

    void dijkstra(int src) {
        vector<int> dist(V, INT_MAX);
        vector<bool> visited(V, false);
        dist[src] = 0;

        for (int i = 0; i < V - 1; i++) {
            int u = -1;
            for (int j = 0; j < V; j++) {
                if (!visited[j] && (u == -1 || dist[j] < dist[u])) u = j;
            }
            visited[u] = true;

            for (int v = 0; v < V; v++) {
                if (adj[u][v] && !visited[v] && dist[u] + adj[u][v] < dist[v])
                    dist[v] = dist[u] + adj[u][v];
            }
        }

        cout << "Shortest distances from node " << src << ":\n";
        for (int i = 0; i < V; i++)
            cout << "To " << i << ": " << dist[i] << "\n";
    }
};

int main() {
    int V, E, u, v, w;
    cout << "Enter vertices and edges: ";
    cin >> V >> E;
    Graph g(V);
    for (int i = 0; i < E; i++) {
        cout << "Enter edge (u v w): ";
        cin >> u >> v >> w;
        g.addEdge(u, v, w);
    }
    int src;
    cout << "Enter source vertex: ";
    cin >> src;
    g.dijkstra(src);
    return 0;
}
```

## Sample Output
```
Enter vertices and edges: 5 7
Enter edge (u v w): 0 1 2
Enter edge (u v w): 0 2 4
Enter edge (u v w): 1 2 1
Enter edge (u v w): 1 3 7
Enter edge (u v w): 2 4 3
Enter edge (u v w): 3 4 2
Enter edge (u v w): 4 1 5
Enter source vertex: 0
Shortest distances from node 0:
To 0: 0
To 1: 2
To 2: 3
To 3: 8
To 4: 6
```

## Pseudocode
- Initialize distances as ∞ except source = 0.  
- Repeatedly pick smallest unvisited vertex.  
- Update neighbors’ distances if shorter path found.  
- Print all shortest distances.
