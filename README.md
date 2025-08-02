# 🗺️ Dijkstra-Based City Navigation System

This Java project simulates a **city navigation system** using **Dijkstra's algorithm** to find the shortest path between two cities on a real map.

## 📌 Features

- **Graph-based pathfinding** between cities using Dijkstra's algorithm
- Reads from `city_coordinates.txt` and `city_connections.txt` to form a graph
- Interactive text-based interface: user enters starting and destination cities
- Visual rendering with `StdDraw`, showing:
  - Map background (`map.png`)
  - Cities and connections
  - Highlighted path from source to destination

## 🏙️ Key Concepts

- Cities are nodes with x/y coordinates and neighbors
- Connections are bi-directional and used to form the graph
- Dijkstra's algorithm is used to compute the shortest path
- The navigation result is drawn and displayed on a background map

This project serves as an educational visualization of graph algorithms applied to a real-world context: finding the optimal travel route between cities.
