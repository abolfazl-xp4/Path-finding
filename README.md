#  Pathfinding Algorithms on Iranian Provincial Centers

This project demonstrates the implementation and comparison of four pathfinding algorithms on **real-world distance data between Iranian provincial centers**. The goal is to find paths between cities and analyze algorithm performance.

---

##  Project Structure

```

Pathfinding_Project/
│
├── Pathfinding.ipynb          # Main notebook with full implementation
├── data/                      # Input Excel files
│   ├── ProvinceCenterDistances.xlsx
│   ├── ProvinceCentersNeighbours.xlsx
│   └── ProvinceCentersStraightLineDistances.xlsx
├── requirements.txt           # Python dependencies
├── README.md                  # Project description
└── LICENSE                    # MIT License

````

---

##  Key Features

- **Graph Construction**: Converts adjacency and distance matrices into a weighted undirected graph.
- **Algorithms Implemented**:
  - **BFS (Breadth-First Search)** — finds shortest path in terms of edges.
  - **DFS (Depth-First Search)** — explores deep paths with backtracking.
  - **A* Search (A-star)** — heuristic-informed optimal search.
  - **Weighted A* Search** — introduces a weight factor to accelerate search.
- **Comparative Analysis**: Measures path length, runtime, visited nodes, and effect of weighting in Weighted A*.
- **Data-Driven**: Uses Excel files with real road distances and straight-line distances for heuristics.

---

##  Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/yourusername/Pathfinding_Project.git
cd Pathfinding_Project
pip install -r requirements.txt
````

---

##  Usage

Open the notebook in Jupyter or Colab:

```bash
jupyter notebook Pathfinding.ipynb
```

Inside the notebook, follow these main steps:

1. **Load Data**:

```python
distances_df, neighbours_df, straight_line_df = load_all_data(show_head=False)
```

2. **Build Graph**:

```python
graph = build_graph(neighbours_df, distances_df)
```

3. **Compare Algorithms**:

```python
results_1 = compare_algorithms("تبریز", "تهران", graph, heuristic, straight_line_df)
results_2 = compare_algorithms("تهران", "اصفهان", graph, heuristic, straight_line_df)
```

4. **Export Results**:

```python
with pd.ExcelWriter("Algorithm_Comparison_Results.xlsx", engine="openpyxl") as writer:
    results_1.to_excel(writer, sheet_name="Tabriz-Tehran", index=False)
    results_2.to_excel(writer, sheet_name="Tehran-Isfahan", index=False)
```

---

##  Example Results Table

| Algorithm   | w   | Path                | Path Length (km) | Visited Nodes | Runtime (s) |
| ----------- | --- | ------------------- | ---------------- | ------------- | ----------- |
| BFS         | -   | تبریز → ... → تهران | 1234.0           | 12            | 0.002       |
| DFS         | -   | تبریز → ... → تهران | 1350.0           | 15            | 0.001       |
| A*          | 1.0 | تبریز → ... → تهران | 1205.0           | 10            | 0.003       |
| Weighted A* | 1.5 | تبریز → ... → تهران | 1210.0           | 8             | 0.002       |

> Weighted A* allows faster search but may produce slightly suboptimal paths depending on the weight factor `w`.

---

##  Notes

* **BFS** guarantees the shortest path in terms of number of edges.

* **DFS** explores deep paths and may not find the shortest path but is memory-efficient.

* **A*** uses an admissible heuristic based on straight-line distances; guarantees optimal path.

* **Weighted A*** prioritizes heuristic, trading off optimality for speed.

* Example weight values for Weighted A*: `w = 1.5, 2.0, 3.0`

* Heuristic should be **admissible** and **consistent** to ensure correct A* behavior.

---

##  License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

##  References

* [A* Search Algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm)
* [Breadth-First Search (BFS)](https://en.wikipedia.org/wiki/Breadth-first_search)
* [Depth-First Search (DFS)](https://en.wikipedia.org/wiki/Depth-first_search)
* [Weighted A* Search](https://www.aaai.org/Papers/JAIR/Vol12/JAIR-1201.pdf)


