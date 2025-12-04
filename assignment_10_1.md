# Assignment 46: Kruskal’s Algorithm Using Adjacency Matrix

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
        if (parent[v] == v) return v;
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

        int cost = 0;
        cout << "Edges in MST:\n";
        for (auto e : edges) {
            if (findParent(e.u, parent) != findParent(e.v, parent)) {
                cout << e.u << " - " << e.v << " : " << e.w << "\n";
                cost += e.w;
                unionSet(e.u, e.v, parent, rank);
            }
        }
        cout << "Total cost of MST: " << cost << "\n";
    }
};

int main() {
    int V;
    cout << "Enter number of vertices: ";
    cin >> V;
    Graph g(V);
    int mat[10][10];
    cout << "Enter adjacency matrix (0 if no edge):\n";
    for (int i = 0; i < V; i++) {
        for (int j = 0; j < V; j++) {
            cin >> mat[i][j];
            if (mat[i][j] && i < j) g.addEdge(i, j, mat[i][j]);
        }
    }
    g.kruskalMST();
    return 0;
}
```

## Sample Output
```
Enter number of vertices: 4
Enter adjacency matrix (0 if no edge):
0 10 6 5
10 0 0 15
6 0 0 4
5 15 4 0
Edges in MST:
2 - 3 : 4
0 - 3 : 5
0 - 1 : 10
Total cost of MST: 19
```

## Pseudocode
- Represent graph using adjacency matrix.
- Convert edges to list with weights.
- Sort edges by weight.
- Use union–find to avoid cycles.
- Select edges until MST has V–1 edges.
