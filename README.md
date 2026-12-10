# DSA Flight Network Management System

A Java-based console application demonstrating Data Structures and Algorithms (DSA) concepts through a flight route and network management system.

## Features
- **Staff Authentication (`AuthManager`)**: Secure login and staff account management backed by local file storage (`staff_data.txt`).
- **Graph-Based Flight Network (`FlightGraph`, `FlightNode`)**: Models airports and flight connections using graph data structures to manage routes and schedules.
- **Network Visualization (`FlightGraphView`)**: Displays flight routes, connections, and network structure clearly in the console.
- **Interactive Console UI (`MenuHandler`, `UIHelper`)**: Provides a structured, user-friendly menu interface for navigating system operations.
- **Persistent Data Storage**: Reads and updates flight network data (`flight_network.txt`) and staff records automatically.

## Tech Stack
- **Language:** Java
- **Core Concepts:** Graph Data Structures, Object-Oriented Programming (OOP), File I/O

## How to Run
1. Clone or download this repository.
2. Open the project in any Java IDE (e.g., IntelliJ IDEA, Eclipse, NetBeans) or navigate to the project folder in your terminal.
3. Compile the Java source files:
   ```bash
   javac *.java
   ```
4. Run the main application:
   ```bash
   java Main
   ```
