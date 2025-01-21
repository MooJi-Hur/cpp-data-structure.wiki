```c++
#include <iostream>
#include <vector>
#include <stack>

using namespace std;

void dfs(const vector<vector<int>>& adjacencyList, int startNode) {
    int nodeCount = adjacencyList.size();
    vector<bool> visited(nodeCount, false);
    stack<int> dfsStack;

    dfsStack.push(startNode);

    while (!dfsStack.empty()) {
        int currentNode = dfsStack.top();
        dfsStack.pop();

        if (visited[currentNode]) continue;

        visited[currentNode] = true;
        cout << "Visited node: " << currentNode << endl;

        for (int neighbor : adjacencyList[currentNode]) {
            if (!visited[neighbor]) {
                dfsStack.push(neighbor);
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

    dfs(adjacencyList, startNode);

    return 0;
}
```