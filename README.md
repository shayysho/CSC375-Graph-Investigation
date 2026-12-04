# CSC375-Graph-Investigation

CSC 375 Graph Investigation: Comparing Adjacency List vs. Adjacency Matrix execution performance in Breadth-First Search (BFS) traversals.

## Team Members
- Skylar Richter
- Shayan Shoukat
- Michelle Harmon

## Repository Structure
- `main.cpp` — C++ benchmark generating random directed graphs (5% edge probability) at sizes 100, 500, 1,000, and 2,500 nodes and timing BFS across Adjacency List and Adjacency Matrix representations.
- `CMakeLists.txt` — CMake build configuration (C++17).
- `report/` — Final Phase 3 report and runtime comparison figures (optional: if you upload your report PDF/DOCX here).

## How to Build and Run

### Option 1: Using CLion
1. Clone this repository (`git clone https://github.com/shayysho/CSC375-Graph-Investigation.git`).
2. Open the project folder in **CLion**; it will automatically load `CMakeLists.txt`.
3. Build and run the `CSC375_Graph_Investigation` target.

### Option 2: Using Terminal (CMake + C++17 Compiler)
```bash
git clone [https://github.com/shayysho/CSC375-Graph-Investigation.git](https://github.com/shayysho/CSC375-Graph-Investigation.git)
cd CSC375-Graph-Investigation
cmake -S . -B build
cmake --build build
./build/CSC375_Graph_Investigation
