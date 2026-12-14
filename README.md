# Where's Waldo Path Optimization

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg?logo=jupyter)](Where's%20Waldo%20path%20optimization.ipynb)
[![Algorithm: Genetic Algorithm](https://img.shields.io/badge/algorithm-genetic-green.svg)](#how-it-works)

A computational project that uses a **Genetic Algorithm (GA)** to find an efficient search path through the 68 known Waldo locations from the first seven *Where's Waldo?* books.

It follows the method from Randal S. Olson's post *"Here's Waldo: Computing the optimal search strategy for finding Waldo."* The notebook covers data exploration, visualization, the GA implementation and the optimization run.

## Features

- Dataset of **68 Waldo locations** across 7 books and 12 pages, with normalized (X, Y) coordinates
- Visualizations of where Waldo tends to hide (location plots and KDE density maps with seaborn)
- A from-scratch genetic algorithm: random path generation, fitness by total Euclidean distance, point and shuffle mutations, elitist selection
- Plots of the best path found as the algorithm evolves
- Configurable number of generations and population size

## Repository contents

| File | Description |
| --- | --- |
| `Where's Waldo path optimization.ipynb` | Notebook with the analysis, GA and plots |
| `wheres-waldo-locations.csv` | Waldo locations: `Book`, `Page`, `X`, `Y` |
| `LICENSE` | MIT License |

## Installation

Requires Python 3 and Jupyter.

```bash
git clone https://github.com/Dark-atoms/waldo-location.git
cd waldo-location
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install numpy pandas matplotlib seaborn jupyter
```

## Usage

Launch Jupyter and open the notebook:

```bash
jupyter notebook "Where's Waldo path optimization.ipynb"
```

Run all cells. The final cell starts the optimization:

```python
run_genetic_algorithm(generations=10000, population_size=100)
```

Both values must be multiples of 10. Fewer generations run faster but give a longer path. The current best path is plotted every 10% of the run.

## How it works

1. **Problem.** Find the ordering of all 68 locations that minimizes the total distance traveled between consecutive locations (a travelling-salesman-style problem).
2. **Genome.** Each agent is one permutation of the locations.
3. **Fitness.** `compute_fitness` sums the Euclidean distance along the path; lower is better.
4. **Evolution.** Each generation, the fittest 10% of agents survive and produce offspring through point mutations (`mutate_agent`) and segment shuffles (`shuffle_mutation`).
5. **Result.** The shortest path found is plotted with `plot_trajectory`.

## Reference

Randal S. Olson, *Here's Waldo: Computing the optimal search strategy for finding Waldo* (2015), [randalolson.com](http://www.randalolson.com/2015/02/03/heres-waldo-computing-the-optimal-search-strategy-for-finding-waldo/).

## License

Released under the [MIT License](LICENSE).
