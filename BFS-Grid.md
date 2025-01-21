```c++
#include <iostream>
#include <vector>
#include <queue>

using namespace std;

constexpr int IS_ACCESSABLE = 1;

constexpr int DIRECTIONS = 4;
constexpr array<pair<int, int>, DIRECTIONS> DELTAS = {
    {-1, 0},  // Up
    {0, 1},   // Right
    {1, 0},   // Down
    {0, -1}   // Left
};

void bfsGrid(vector<vector<int>>& grid, int startRow, int startCol) {
    int rowCount = grid.size();
    int colCount = grid[0].size();
    vector<vector<bool>> visited(rowCount, vector<bool>(colCount, false));
    queue<pair<int, int>> bfsQueue;

    visited[startRow][startCol] = true;
    bfsQueue.push({startRow, startCol});

    while (!bfsQueue.empty()) {
        auto [currentRow, currentCol] = bfsQueue.front();
        bfsQueue.pop();

        cout << "Visited cell: (" << currentRow << ", " << currentCol << ")\n";

        for (const auto& [deltaRow, deltaCol] : DELTAS) {
            int nextRow = currentRow + deltaRow;
            int nextCol = currentCol + deltaCol;

            bool isAboveMin = (nextRow >= 0 && nextCol >= 0);
            bool isBelowMax = (nextRow < rowCount && nextCol < colCount);
            bool isInBounds = isAboveMin && isBelowMax;

            bool isSafeNext = isInBounds && (isInBounds && grid[nextRow][nextCol] == IS_ACCESSIBLE);
            bool canMoveNext = isSafeNext && !visited[nextRow][nextCol]

            if (canMoveNext) {
                visited[nextRow][nextCol] = true;
                bfsQueue.push({nextRow, nextCol});
            }
        }
    }
}

int main() {
    int rowCount, colCount;
    cin >> rowCount >> colCount;

    vector<vector<int>> grid(rowCount, vector<int>(colCount));

    for (int row = 0; row < rowCount; ++row) {
        for (int col = 0; col < colCount; ++col) {
            cin >> grid[row][col];
        }
    }

    int startRow, startCol;
    cin >> startRow >> startCol;

    bfsGrid(grid, startRow, startCol);

    return 0;
}
```