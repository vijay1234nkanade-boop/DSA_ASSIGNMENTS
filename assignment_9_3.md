# Assignment 43: Kruskal’s Algorithm Using Adjacency List

## Code (C++)
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

struct Edge {
    int u, v, w;
};

class Graph {
    int V;
    vector<Edge> edges;

    int find(vector<int>& parent, int i) {
        if (parent[i] == i) return i;
        return parent[i] = find(parent, parent[i]);
    }

    void unionSet(vector<int>& parent, vector<int>& rank, int x, int y) {
        int rx = find(parent, x);
        int ry = find(parent, y);
        if (rx != ry) {
            if (rank[rx] < rank[ry]) parent[rx] = ry;
            else if (rank[rx] > rank[ry]) parent[ry] = rx;
            else { parent[ry] = rx; rank[rx]++; }
        }
    }

public:
    Graph(int v): V(v) {}

    void addEdge(int u, int v, int w) {
        edges.push_back({u, v, w});
    }

    void kruskalMST() {
        sort(edges.begin(), edges.end(), [](Edge a, Edge b){ return a.w < b.w; });
        vector<int> parent(V), rank(V, 0);
        for (int i = 0; i < V; i++) parent[i] = i;

        cout << "Edges in MST:\n";
        int minCost = 0;
        for (auto e : edges) {
            int ru = find(parent, e.u);
            int rv = find(parent, e.v);
            if (ru != rv) {
                cout << e.u << " - " << e.v << " : " << e.w << "\n";
                minCost += e.w;
                unionSet(parent, rank, ru, rv);
            }
        }
        cout << "Total Cost: " << minCost << "\n";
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
    g.kruskalMST();
    return 0;
}
```

## Sample Output
```
Enter number of vertices: 4
Enter number of edges: 5
Enter edge (u v w): 0 1 10
Enter edge (u v w): 0 2 6
Enter edge (u v w): 0 3 5
Enter edge (u v w): 1 3 15
Enter edge (u v w): 2 3 4
Edges in MST:
2 - 3 : 4
0 - 3 : 5
0 - 1 : 10
Total Cost: 19
```

## Pseudocode
- Represent edges (u, v, w).  
- Sort by weight.  
- Use Disjoint Set (Union-Find) to avoid cycles.  
- Add edges until MST has V-1 edges.
