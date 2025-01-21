# Variable Naming Conventions for BFS and DFS

## General Graph Variables
- `nodeCount`: Number of nodes in the graph.
- `edgeCount`: Number of edges in the graph.
- `adjacencyList`: Representation of the graph using adjacency lists.
- `grid`: Represents the grid or map in 2D grid problems.
- `bfsQueue`: Queue used for BFS traversal.
- `dfsStack`: Stack used for DFS traversal.

---

## Direction and Movement Variables
- `DIRECTIONS`: Represents movement directions for up, down, left, and right.
- `DELTAS`: Represents the row and column changes for each direction.

### Example:
```cpp
constexpr int DIRECTIONS = 4;
constexpr array<pair<int, int>, DIRECTIONS> DELTAS = {
    {-1, 0},  // Up
    {0, 1},   // Right
    {1, 0},   // Down
    {0, -1}   // Left
};

for (auto [deltaRow, deltaCol] : DELTAS) {
    int nextRow = currentRow + deltaRow;
    int nextCol = currentCol + deltaCol;

    // Use nextRow and nextCol
}
```

---

## Grid Traversal Variables
- `rowCount`: Number of rows in the grid.
- `colCount`: Number of columns in the grid.
- `rowIndex`: Current row index in the grid.
- `colIndex`: Current column index in the grid.
- `currentRow`: Represents the current row during traversal.
- `currentCol`: Represents the current column during traversal.
- `nextRow`, `nextCol`: Next row and column indices to be processed.
- `IS_ACCESSIBLE`: Represents a cell in the grid that can be accessed (e.g., value 1).

---

## Boundary Conditions for Grid Traversal
- `isAboveMin`: Checks if the next row and column are above the minimum bounds (>= 0).
- `isBelowMax`: Checks if the next row and column are below the maximum bounds (< rowCount, colCount).
- `isInBounds`: Combines `isAboveMin` and `isBelowMax` to ensure the next position is within the grid boundaries.
- `isSafeNext`: Ensures the next cell is within bounds and accessible (e.g., not blocked).
- `canMoveNext`: Final condition combining `isSafeNext` and unvisited status for the next position.

### Example:
```cpp
bool isAboveMin = (nextRow > -1 && nextCol > -1);
bool isBelowMax = (nextRow < rowCount && nextCol < colCount);
bool isInBounds = isAboveMin && isBelowMax;

// Safety check for the next cell
bool isSafeNext = (isInBounds && grid[nextRow][nextCol] == IS_ACCESSIBLE);

// Final condition to determine if moving to the next cell is possible
bool canMoveNext = isSafeNext && !visited[nextRow][nextCol];

if (canMoveNext) {
    ...
}
```

---

## Distance and Path Variables
- `shortestDistance`: Stores the shortest distance for BFS traversal.
- `minStep`: Represents the minimum steps required for specific grid problems.
- `pathDepth`: Stores the depth of the path during DFS traversal.

---

## Node and Neighbor Variables
- `visited`: Tracks whether a node or cell has been visited.
- `currentNode`: Represents the current node being processed.
- `neighbor`: Represents a neighboring node of the current node.
