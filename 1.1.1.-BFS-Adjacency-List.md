```c++
#include <iostream>
#include <vector>
#include <queue>

using namespace std;

void bfs(const vector<vector<int>>& adjacencyList, int startNode) {
    int nodeCount = adjacencyList.size();
    vector<bool> visited(nodeCount, false);
    queue<int> bfsQueue;

    visited[startNode] = true;
    bfsQueue.push(startNode);

    while (!bfsQueue.empty()) {
        int currentNode = bfsQueue.front();
        bfsQueue.pop();

        cout << "Visited node: " << currentNode << endl;

        for (int neighbor : adjacencyList[currentNode]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                bfsQueue.push(neighbor);
            }
        }
    }
}

int main() {
    int nodeCount, edgeCount;
    cin >> nodeCount >> edgeCount;

    vector<vector<int>> adjacencyList(nodeCount);

    for (int i = 0; i < edgeCount; ++i) {
        int u, v;
        cin >> u >> v;
        adjacencyList[u].push_back(v);
        adjacencyList[v].push_back(u); // Remove this line for directed graphs
    }

    int startNode;
    cin >> startNode;

    bfs(adjacencyList, startNode);

    return 0;
}
```
