# Assignment 49: Kruskal’s Algorithm Using Adjacency List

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

public:
    Graph(int v): V(v) {}

    void addEdge(int u, int v, int w) {
        edges.push_back({u, v, w});
    }

    int findParent(int v, vector<int>& parent) {
        if (v == parent[v]) return v;
        return parent[v] = findParent(parent[v], parent);
    }

    void unionSet(int a, int b, vector<int>& parent, vector<int>& rank) {
        a = findParent(a, parent);
        b = findParent(b, parent);
        if (a != b) {
            if (rank[a] < rank[b]) parent[a] = b;
            else if (rank[a] > rank[b]) parent[b] = a;
            else {
                parent[b] = a;
                rank[a]++;
            }
        }
    }

    void kruskalMST() {
        sort(edges.begin(), edges.end(), [](Edge a, Edge b){ return a.w < b.w; });
        vector<int> parent(V), rank(V, 0);
        for (int i = 0; i < V; i++) parent[i] = i;

        int totalCost = 0;
        cout << "Edges in MST:\n";
        for (auto e : edges) {
            if (findParent(e.u, parent) != findParent(e.v, parent)) {
                cout << e.u << " - " << e.v << " : " << e.w << "\n";
                totalCost += e.w;
                unionSet(e.u, e.v, parent, rank);
            }
        }
        cout << "Total cost of MST: " << totalCost << "\n";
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
Total cost of MST: 19
```

## Pseudocode
- Represent graph with edge list (u, v, w).  
- Sort by weight.  
- Use union-find to avoid cycles.  
- Add edges to MST until V-1 edges are included.
