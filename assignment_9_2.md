# Assignment 42: Prim's Algorithm Using Adjacency List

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
    Graph(int v) : V(v) {
        adj.resize(V);
    }

    void addEdge(int u, int v, int w) {
        adj[u].push_back({v, w});
        adj[v].push_back({u, w});
    }

    void primMST() {
        vector<int> key(V, 1e9);
        vector<int> parent(V, -1);
        vector<bool> inMST(V, false);

        priority_queue<pii, vector<pii>, greater<pii>> pq;
        pq.push({0, 0});
        key[0] = 0;

        while (!pq.empty()) {
            int u = pq.top().second;
            pq.pop();
            inMST[u] = true;

            for (auto [v, w] : adj[u]) {
                if (!inMST[v] && w < key[v]) {
                    key[v] = w;
                    pq.push({w, v});
                    parent[v] = u;
                }
            }
        }

        cout << "Edge  Weight\n";
        for (int i = 1; i < V; i++)
            cout << parent[i] << " - " << i << "  " << key[i] << "\n";
    }
};

int main() {
    int V, E, u, v, w;
    cout << "Enter number of vertices: ";
    cin >> V;
    Graph g(V);
    cout << "Enter number of edges: ";
    cin >> E;
    for (int i = 0; i < E; i++) {
        cout << "Enter edge (u v w): ";
        cin >> u >> v >> w;
        g.addEdge(u, v, w);
    }
    g.primMST();
    return 0;
}
```

## Sample Output
```
Enter number of vertices: 5
Enter number of edges: 7
Enter edge (u v w): 0 1 2
Enter edge (u v w): 0 3 6
Enter edge (u v w): 1 2 3
Enter edge (u v w): 1 3 8
Enter edge (u v w): 1 4 5
Enter edge (u v w): 2 4 7
Enter edge (u v w): 3 4 9
Edge  Weight
0 - 1  2
1 - 2  3
0 - 3  6
1 - 4  5
```

## Pseudocode
- Use adjacency list (vector of pairs).  
- Initialize keys = ∞, select vertex 0 as start.  
- Use min-priority queue to pick smallest edge.  
- Update keys and parents.  
- Print MST edges.
