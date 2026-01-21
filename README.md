# US Road Network Analysis using Neo4j

## Project Overview
This project analyzes a large-scale US road network using Neo4j Enterprise Edition and the Graph Data Science (GDS) library. Intersections are modeled as nodes, and roads are modeled as weighted relationships.

The project demonstrates graph ingestion, connectivity analysis, shortest-path computation, centrality analysis, and visualization.

## Dataset
- Intersections: 87,575
- Roads: 121,961

The dataset was preprocessed into:
- nodes.csv (intersection attributes)
- edges.csv (road connections)

## Tools & Technologies
- Neo4j Enterprise Edition
- Neo4j Graph Data Science (GDS) 2.24.0
- Python (Pandas, Plotly)
- Jupyter Notebook

## Tasks Implemented
1. Total number of intersections and roads
2. Shortest path computation
3. Degree threshold queries
4. Betweenness centrality analysis
5. Metrics dashboard
6. Degree distribution analysis
7. Top 10 most connected intersections
8. Intersection categorization by degree
9. Degree distribution visualization

## How to Run
1. Place `nodes.csv` and `edges.csv` in Neo4j's import directory
2. Execute Cypher scripts in order from the `cypher/` folder
3. Run Jupyter notebooks for analysis and visualization

## Author
Big Data Analytics – Hands-On Neo4j Project
