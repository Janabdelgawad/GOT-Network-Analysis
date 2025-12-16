# Game of Thrones Social Network Analysis using NetworkX in Python

This project performs a **social network analysis** on Game of Thrones Season 3 characters using **Python**, **NetworkX**, and **Matplotlib**. It covers graph construction, visualization, network statistics, and centrality measures.

---

## Features

1. **Data Loading and Cleaning**

   * Reads node and edge data from CSV files
   * Cleans house names and colors for visualization

2. **Graph Construction**

   * Creates an undirected weighted graph from edge list
   * Adds node attributes: `house` and `color`
   * Sets edge weights based on interaction strength

3. **Graph Visualization**

   * Plots the full network with node colors by house
   * Edge widths correspond to interaction weights
   * Labels nodes with character names
   * Generates legend for houses

4. **Basic Network Statistics**

   * Number of nodes and edges
   * Average degree
   * Number of houses
   * Graph type (Directed/Undirected)
   * Number of characters per house

5. **Centrality Measures**

   * Degree Centrality
   * Betweenness Centrality
   * Closeness Centrality (weighted)
   * Eigenvector Centrality
   * PageRank
   * Identifies top characters overall and per house

6. **Reporting and Export**

   * Creates summary DataFrames of top characters
   * Optional CSV exports for reports:

     * `top_influential_characters.csv`
     * `most_influential_characters.csv`
     * `top_characters_per_house_with_n.csv`

---

## Requirements

* Python 3.x
* pandas
* networkx
* matplotlib

Install dependencies with:

```bash
pip install pandas networkx matplotlib
```

---

## Usage

1. Place the node and edge CSV files in your working directory.
2. Update file paths in the script if necessary.
3. Run the script to:

   * Generate and visualize the GOT character network
   * Compute basic statistics and centrality measures
   * Export top character reports to CSV files

---

## Outputs & Visualizations

* **Network Graph:** Visual representation with nodes colored by house and edge widths proportional to interactions
* **Statistics:** Nodes, edges, average degree, houses, number of characters per house
* **Centrality:** Top characters by various centrality metrics
* **CSV Reports:** Save results for further analysis or reporting

---

## Notes

* Node colors are adjusted to be visible on white background
* Weighted closeness centrality uses Dijkstra’s algorithm
* All graphs are undirected and weighted based on interactions
* Centrality metrics can highlight key characters within the network and per house

---

## Purpose

The analysis allows for understanding the **social structure** of GOT Season 3 characters, identifying **influential characters**, and visualizing **inter-house relationships**. It demonstrates practical applications of social network analysis using Python.
