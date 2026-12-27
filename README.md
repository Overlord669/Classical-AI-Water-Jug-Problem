# Water Jug Problem Using Breadth-First Search (BFS)

## 1. Project Overview

This project demonstrates the application of Classical Artificial Intelligence through the Water Jug Problem.

The objective is to measure exactly 2 litres of water using two containers with fixed capacities of 4 litres and 3 litres.

The problem is modelled as a state-space search problem and solved using the Breadth-First Search (BFS) algorithm.

## 2. Problem Definition

Two water jugs are available:

- Jug A: 4 litres capacity.
- Jug B: 3 litres capacity.
- Target: Exactly 2 litres.

The initial state is (0, 0), meaning both jugs are empty.

The goal is to reach a state where either jug contains exactly 2 litres.

## 3. State-Space Representation

Each state is represented as:

`(A, B)`

Where:
- A represents the amount of water in Jug A.
- B represents the amount of water in Jug B.

The state space contains all valid combinations within the capacities of both jugs.

## 4. Available Actions

The agent can perform six operations:

1. Fill Jug A.
2. Fill Jug B.
3. Empty Jug A.
4. Empty Jug B.
5. Pour water from Jug A into Jug B.
6. Pour water from Jug B into Jug A.

## 5. Algorithm Used

The project uses Breadth-First Search (BFS).

BFS explores the state space level by level using a First-In, First-Out (FIFO) queue.

A visited-state set prevents repeated exploration of previously visited states.

Because every action has equal cost, BFS finds a solution with the minimum number of actions.

## 6. Solution Path

The algorithm successfully finds the following sequence:

| Step | State | Action |
|---|---|---|
| 0 | (0, 0) | Initial State |
| 1 | (0, 3) | Fill Jug B |
| 2 | (3, 0) | Pour Jug B into Jug A |
| 3 | (3, 3) | Fill Jug B |
| 4 | (4, 2) | Pour Jug B into Jug A |

Final result: Exactly 2 litres in Jug B.

## 7. Technologies Used

- Python
- Google Colab
- Breadth-First Search
- Matplotlib
- Collections module

## 8. How to Run the Project

1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Run the notebook cells sequentially.
4. Observe the search results and visualization.

## 9. Complexity Analysis

Let V represent the number of reachable states and E represent the number of valid transitions.

- Time Complexity: O(V + E)
- Space Complexity: O(V)

BFS stores visited states and pending states in memory.

## 10. Conclusion

This project demonstrates how classical AI techniques can solve practical problem-solving tasks through state-space representation and systematic search.

By implementing Breadth-First Search, the program successfully identifies the shortest sequence of actions required to achieve the target quantity.

The project strengthened my understanding of state-space modelling, search algorithms, goal testing and algorithmic problem-solving.
