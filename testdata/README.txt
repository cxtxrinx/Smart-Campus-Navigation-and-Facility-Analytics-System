# Smart Campus Navigation and Facility Analytics System

**Project 2 - Final Submission**

## Project Overview

This project is a C++ program that helps organize information about a university campus. It uses different data structures to manage facilities, show connections between campus buildings, and organize academic departments.

Users can look up facilities, view reports, find paths between buildings, and add or search for departments.

## Data Structures Used

### 1. Custom Hash Table

- Stores facility information using facility IDs.
- Uses a vector of lists with 101 buckets.
- Calculates the hash using `hash = hash * 31 + character`.
- Calculates the bucket index using `hash % tableSize`.
- Uses separate chaining to handle collisions.
- Keeps track of hash table collisions.
- Allows users to search for facilities by ID.

### 2. Campus Graph

- Stores campus buildings and their connections using an undirected and unweighted graph.
- Uses an adjacency list to keep track of which buildings are connected.
- Displays the campus graph and its statistics.
- Uses BFS to find reachable buildings and their distances.
- Uses BFS and parent tracking to find the shortest path between two buildings.
- Reports graph connectivity, buildings with the highest degree, isolated buildings, and connected components.

### 3. Department Tree

- Stores the university's department structure using a general tree.
- Allows users to add and search for departments.
- Displays departments using preorder, postorder, and level-order traversal.
- Shows the total number of departments, leaves, and tree height.
- Includes a destructor to free the memory used by the tree.

## Application Features

- Loads buildings, connections, facilities, and departments from text files.
- Displays all facilities.
- Searches for facilities by ID, name, or category.
- Shows a report of facility categories and their counts.
- Displays campus buildings and their connections.
- Shows graph statistics and connectivity information.
- Uses BFS to find reachable buildings.
- Finds the shortest path between buildings.
- Allows users to add and search for departments.
- Displays the department hierarchy and three different traversal orders.
- Shows department tree statistics.
- Includes validation for invalid input and records.
- Supports custom data directories for testing.

## Main Menu

The program provides the following options:

1. View all facilities
2. Search facility by ID
3. Search facility by name
4. Search facility by category
5. View campus graph
6. Display graph counts and degrees
7. Find reachable buildings (BFS)
8. Find shortest path (BFS)
9. Add department
10. Search department
11. Display department hierarchy
12. Preorder traversal
13. Postorder traversal
14. Level-order traversal
15. Department statistics
16. Facility category report
17. Graph connectivity report
18. Exit

## Project File Structure

    Smart-Campus-Navigation-and-Facility-Analytics-System/
    |
    |-- data/
    |   |-- buildings.txt
    |   |-- connections.txt
    |   |-- facilities.txt
    |   |-- departments.txt
    |
    |-- include/
    |   |-- CampusGraph.h
    |   |-- DepartmentTree.h
    |   |-- Facilities.h
    |   |-- FacilitiesManager.h
    |   |-- HashTable.h
    |
    |-- src/
    |   |-- CampusGraph.cpp
    |   |-- DepartmentTree.cpp
    |   |-- FacilitiesManager.cpp
    |   |-- HashTable.cpp
    |
    |-- tests/
    |   |-- CampusGraphTest.cpp
    |   |-- DepartmentTreeEdgeTest.cpp
    |   |-- DepartmentTreeTest.cpp
    |   |-- FacilitiesTest.cpp
    |
    |-- testdata/
    |   |-- CONTRIBUTIONS.txt
    |   |-- design_document.txt
    |   |-- README.txt
    |
    |-- main.cpp
    |-- README.md
    |-- test_results.txt
    |-- .gitignore

## Compilation and Execution

The project is written in C++17 and can be compiled using g++.

### Linux, Mac, and UNT CSE CELL Server

From the main project folder, run:

    g++ -std=c++17 -Wall -Wextra -g -Iinclude main.cpp src/*.cpp -o campus

To start the program:

    ./campus

### Windows

To compile the program:

    g++ -std=c++17 -Wall -Wextra -g -Iinclude main.cpp src/*.cpp -o SmartCampus.exe

To start the program in PowerShell:

    .\SmartCampus.exe

### Custom Data Directory

The program loads its information from the `data/` folder by default. A different data directory can also be provided when running the program.

Linux or Mac:

    ./campus testdata/case1

Windows:

    .\SmartCampus.exe testdata/case1

The custom directory must exist and contain the four required data files.

## Testing

We created separate test files to check the facility manager, campus graph, and department tree.

The tests can be compiled from the main project folder using the following commands.

### Campus Graph

    g++ -std=c++17 -Wall -Wextra -g -Iinclude src/CampusGraph.cpp tests/CampusGraphTest.cpp -o CampusGraphTest

    ./CampusGraphTest

### Department Tree

    g++ -std=c++17 -Wall -Wextra -g -Iinclude src/DepartmentTree.cpp tests/DepartmentTreeTest.cpp -o DepartmentTreeTest

    ./DepartmentTreeTest

### Department Tree Edge Cases

    g++ -std=c++17 -Wall -Wextra -g -Iinclude src/DepartmentTree.cpp tests/DepartmentTreeEdgeTest.cpp -o
