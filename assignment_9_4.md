# Assignment 44: Dijkstra’s Algorithm Using Adjacency List

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

typedef pair<int, int> pii;

class Graph {
    int V;
    vector<vector<pii>> adj;

public:
    Graph(int v): V(v) { adj.resize(V); }

    void addEdge(int u, int v, int w) {
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }

    void dijkstra(int src) {
        vector<int> dist(V, 1e9);
        dist[src] = 0;
        priority_queue<pii, vector<pii>, greater<pii>> pq;
        pq.push({0, src});

        while (!pq.empty()) {
            int u = pq.top().second;
            int d = pq.top().first;
            pq.pop();
            if (d > dist[u]) continue;

            for (auto [v, w] : adj[u]) {
                if (dist[v] > dist[u] + w) {
                    dist[v] = dist[u] + w;
                    pq.push({dist[v], v});
                }
            }
        }

        cout << "Shortest distances from node " << src << ":\n";
        for (int i = 0; i < V; i++)
            cout << "To " << i << ": " << dist[i] << "\n";
    }
};

int main() {
    int V, E, u, v, w, src;
    cout << "Enter vertices and edges: ";
    cin >> V >> E;
    Graph g(V);
    for (int i = 0; i < E; i++) {
        cout << "Enter edge (u v w): ";
        cin >> u >> v >> w;
        g.addEdge(u, v, w);
    }
    cout << "Enter source vertex: ";
    cin >> src;
    g.dijkstra(src);
    return 0;
}
```

## Sample Output
```
Enter vertices and edges: 5 6
Enter edge (u v w): 0 1 2
Enter edge (u v w): 0 2 4
Enter edge (u v w): 1 2 1
Enter edge (u v w): 1 3 7
Enter edge (u v w): 2 4 3
Enter edge (u v w): 3 4 2
Enter source vertex: 0
Shortest distances from node 0:
To 0: 0
To 1: 2
To 2: 3
To 3: 8
To 4: 6
```

## Pseudocode
- Represent weighted graph as adjacency list.  
- Use min-heap (priority queue).  
- Initialize all distances to ∞, source = 0.  
- Update neighbors if shorter path found.  
- Print final shortest distances.
