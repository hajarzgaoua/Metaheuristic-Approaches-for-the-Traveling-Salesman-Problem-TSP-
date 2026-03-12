# Metaheuristics for the Traveling Salesman Problem (TSP)

## Project Overview

This project studies the **Traveling Salesman Problem (TSP)** using heuristic and metaheuristic optimization techniques.

The objective is to determine the **shortest possible route that visits each city exactly once and returns to the starting city**.

Because TSP is an **NP-hard combinatorial optimization problem**, exact algorithms become inefficient for large instances.
Therefore, this project focuses on **heuristics and metaheuristics** to obtain high-quality approximate solutions.

## Implemented Methods

### 1. Greedy Heuristic – Nearest Neighbor

A constructive heuristic that builds a route by always selecting the **closest unvisited city**.

To improve solution quality, the algorithm uses **multi-start strategy (V0 = 5)** with different starting cities.

### 2. Threshold Accepting (TA)

A metaheuristic improvement method combined with **2-opt neighborhood**.

A neighbor solution is accepted if:

f(x_neighbor) − f(x) ≤ S

where **S** is a decreasing threshold that allows limited deterioration to escape local minima.

### 3. Simulated Annealing (SA)

A probabilistic metaheuristic inspired by the **annealing process in physics**.

A neighbor solution is accepted if:

Δ < 0

or with probability:

P = exp(-Δ / T)

where **T** is the temperature that gradually decreases.

Parameters used:

* Initial temperature: T0 = 1000
* Minimum temperature: Tmin = 0.1
* Cooling factor: α = 0.95
* Maximum iterations: 500

### 4. Hybrid Metaheuristic Approach

The project proposes a **hybrid method** combining:

1. Multi-start Greedy construction
2. Simulated Annealing exploration
3. Threshold Accepting intensification

This combination improves both **exploration and exploitation of the search space**, leading to more stable and better solutions.

## Dataset

Experiments were conducted on **five TSPLIB benchmark instances**:

* pr76 (76 cities)
* att48 (48 cities)
* a280 (280 cities)
* att532 (532 cities)
* ali535 (535 cities)

These instances were selected to evaluate algorithm performance on **different problem sizes**.

## Evaluation Metrics

The algorithms are compared based on:

* Tour cost (total distance)
* Execution time
* Relative gain compared to the greedy solution

Gain formula:

Gain(%) = 100 × (C_greedy − C_meta) / C_greedy

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib

## Author

Hajar ZGAOUA
Master – Artificial Intelligence & Operations Research
Faculty of Sciences – Moulay Ismail University
