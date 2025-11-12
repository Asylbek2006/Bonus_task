# Minimum Spanning Tree (MST) - Edge Removal and Reconnection Algorithm

## 🎯 Project Objective

This project implements an algorithm for removing an edge from a Minimum Spanning Tree (MST) and replacing it with an alternative edge while maintaining the tree structure. The algorithm leverages fundamental properties of MSTs in graph theory.

## 📊 Graph Structure

### Initial Graph:
```
Vertices (5): 0, 1, 2, 3, 4
Edges (7):
0──2──1──3──2
│    │    │
6    5    7
│    │    │
3──9──4──7──2
```

### Edge Weights Table:

| Edge | Weight | Description |
|------|--------|-------------|
| 0-1 | 2 | Lightest edge |
| 0-3 | 6 | Primary connection |
| 1-2 | 3 | Edge to be removed |
| 1-3 | 8 | Alternative connection |
| 1-4 | 5 | MST component |
| 2-4 | 7 | Replacement edge |
| 3-4 | 9 | Heaviest edge |

## 🔄 Algorithm Stages

### Stage 1: MST Construction (Kruskal's Algorithm)

```
📈 MST Construction Process:
1. Sort edges by weight: [2, 3, 5, 6, 7, 8, 9]
2. Check for cycles using Disjoint Set
3. Select 4 edges (V-1 = 4)
```

**Resulting MST:**
```
MST Edges:
✅ (0-1: 2)
✅ (1-2: 3) 
✅ (1-4: 5)
✅ (0-3: 6)
```
**Total Weight: 16**

### Stage 2: Edge Removal

```
🗑️ Removed Edge: (1-2: 3)
```

**MST After Removal:**
```
📉 Broken MST:
(0-1: 2)
(1-4: 5) 
(0-3: 6)
```

### Stage 3: Component Identification (DFS)

```
🔍 Component Separation:
Component 1: {0, 1, 3, }-
Component 2: {2}           ← Isolated vertex
```

### Stage 4: Replacement Edge Search

```
🔎 Possible Replacement Edges:
- (1-2: 3)  ❌ REMOVED
- (1-3: 8)  ❌ SAME COMPONENT
- (2-4: 7)  ✅ SELECTED
- (3-4: 9)  ❌ SAME COMPONENT
```

**Selected Replacement:** `(2-4: 7)`

### Stage 5: New MST Construction

```
🔄 New MST Structure:
✅ (0-1: 2)
✅ (1-4: 5) 
✅ (0-3: 6)
✅ (2-4: 7)  ← NEW EDGE
```

**New Total Weight: 20**

## 📈 Weight Comparison

| Stage | Total Weight | Change | Description |
|-------|-------------|---------|-------------|
| Initial MST | 16 | - | Optimal solution |
| After Edge Removal | 13 | -3 | Broken MST |
| After Replacement | 20 | +7 | New optimal solution |

## 🏗️ Project Architecture

```
Bonus_taskk/
├── src/
│   ├── main/
│   │   └── java/
│   │       └── org/
│   │           └── example/
│   │               ├── Main.java          🎯 Main application
│   │               ├── Graph.java         📊 Graph class
│   │               ├── Edge.java          🔗 Edge class
│   │               └── DisjointSet.java   🔄 Union-Find data structure
│   └── test/
│       └── java/
│           └── org/
│               └── example/
│                   └── MSTTest.java       🧪 Unit tests
├── pom.xml                               📦 Maven configuration
└── README.md                            📚 Documentation
```

## 💻 Technology Stack

- **Java 11** - Primary programming language
- **JUnit 5** - Unit testing framework
- **Maven** - Project management and build tool
- **Kruskal's Algorithm** - MST construction
- **Union-Find (Disjoint Set)** - Cycle detection
- **DFS** - Component identification

## 🧪 Testing Strategy

### Test Cases Coverage:

```java
@Test
void testMSTConstruction() {
    // Verify MST is correctly constructed
    assertEquals(16, totalWeight);
    assertEquals(4, mst.size());
}

@Test  
void testEdgeRemovalAndReplacement() {
    // Test edge removal and reconnection logic
    assertEquals(7, replacement.w);
    assertEquals(20, newTotalWeight);
}
```

## 🚀 How to Run

### Prerequisites:
- Java JDK 11 or higher
- Maven 3.6+

### Execution Steps:

1. **Clone and navigate to project:**
   ```bash
   cd Bonus_taskk
   ```

2. **Compile and run tests:**
   ```bash
   mvn clean test
   ```

3. **Execute main application:**
   ```bash
   mvn compile exec:java -Dexec.mainClass="org.example.Main"
   ```

4. **Build executable JAR:**
   ```bash
   mvn clean package
   java -jar target/bonus-task-mst-1.0.0.jar
   ```

## 📋 Class Responsibilities

### Edge.java
- Represents graph edges with vertices and weight
- Implements `Comparable` for sorting by weight
- Provides string representation for debugging

### DisjointSet.java
- Implements Union-Find data structure
- Handles cycle detection during MST construction
- Uses path compression and union by rank optimizations

### Graph.java
- Manages graph structure and MST operations
- Implements Kruskal's algorithm for MST construction
- Handles edge removal and replacement logic
- Uses DFS for component identification

### Main.java
- Demonstrates the complete workflow
- Provides clear output for each algorithm stage
- Serves as usage example

## 🔧 Key Algorithms

### Kruskal's Algorithm
```java
public List<Edge> buildMST() {
    List<Edge> sortedEdges = new ArrayList<>(allEdges);
    Collections.sort(sortedEdges);
    DisjointSet uf = new DisjointSet(V);
    
    for (Edge edge : sortedEdges) {
        if (uf.union(edge.u, edge.v)) {
            mst.add(edge);
            if (mst.size() == V - 1) break;
        }
    }
    return new ArrayList<>(mst);
}
```

### Component Identification
```java
public Set<Integer>[] findComponents(int u, int v) {
    // Build adjacency list from current MST
    // Perform DFS to identify connected components
    // Return two disjoint sets of vertices
}
```

### Replacement Edge Search
```java
public Edge findReplacementEdge(Set<Integer>[] components) {
    // Find minimum weight edge connecting two components
    // Exclude edges already in MST and the removed edge
    // Return optimal replacement edge
}
```

## 📊 Performance Analysis

| Operation | Time Complexity | Space Complexity |
|-----------|----------------|------------------|
| MST Construction | O(E log E) | O(V + E) |
| Edge Removal | O(1) | O(1) |
| Component Identification | O(V + E) | O(V) |
| Replacement Search | O(E) | O(1) |

## 🎯 Use Cases

- **Network Design**: Optimizing communication networks when links fail
- **Infrastructure Planning**: Re-routing utilities when connections break
- **Cluster Analysis**: Maintaining connectivity in data clustering
- **Robotics**: Path planning and sensor network maintenance

## 🔍 Key Insights

1. **MST Property**: Removing any edge from MST creates exactly two connected components
2. **Optimal Replacement**: The minimum weight edge connecting these components forms the new MST
3. **Efficiency**: The algorithm maintains optimal time complexity for dynamic MST updates
4. **Robustness**: Handles various graph configurations and edge removal scenarios

## 📝 Conclusion

This implementation successfully demonstrates dynamic MST maintenance through edge removal and reconnection. The algorithm ensures optimal tree reconstruction while maintaining efficiency and correctness across various test scenarios. The modular design allows for easy extension and integration into larger graph processing systems.