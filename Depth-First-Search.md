# Depth First Search

## Definition

Algorithm for traversing/searching tree or graph data structures. It starts at the root and explores as far as possible along each branch before backtracking.

## Steps:

1. Start at a node (the root).
2. Label the node as visited.
3. Recurse on unvisited neighbor nodes.
4. Backtrack when no more unvisited neighbors exist.

## Example algorithm: DFS (Recursive)

Pseudo-code:
```
func dfs(graph, node, visited)
    
    if node is not in visited:
        visited.add(node)

        for each neighbor of node:
            dfs(graph, neighbor, visited)
```

## Analyze
- Time Complexity: O(V + E)
   - V = number of nodes (vertices)
   - E = number of edges
   - Worst Case: DFS visits every node and edge.
- Space Complexity: O(V)
   - In the worst case, the space is used by the recursion stack or the stack for visited nodes
      - Can be as large as the number of vertices (V).


