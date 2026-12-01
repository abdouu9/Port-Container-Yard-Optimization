# Port Container Yard Optimization & Stacking Decision-Support Model

A Python-based decision-support project developed during an end-of-year internship at **Marsa Maroc**, focused on optimizing container placement within a simulated port yard.

The solution evaluates candidate storage stacks for each container using a weighted scoring algorithm. It combines operational constraints and logistical objectives to improve voyage-based grouping, reduce RTG travel distance, limit re-handling operations, and anticipate container departures.

> **Project scope:** This work is a proof of concept developed and evaluated through simulation using structured Excel data. It demonstrates an optimization approach; it is not presented as a production deployment or a live integration with port operations.

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Objectives](#objectives)
- [Input Data](#input-data)
- [Operational Constraints](#operational-constraints)
- [Optimization Methodology](#optimization-methodology)
- [Scoring Algorithm](#scoring-algorithm)
- [Simulation Workflow](#simulation-workflow)
- [Results](#results)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Running the Project](#running-the-project)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Detailed Report](#detailed-report)
- [Project Information](#project-information)

## Project Overview

Container terminals must organize large numbers of containers across yard zones, blocks, and stacks while considering storage capacity, container characteristics, vessel schedules, and handling equipment movements.

A poorly planned placement strategy can increase RTG travel distance, create unnecessary re-handling operations, make containers harder to access before vessel departures, and reduce the efficiency of loading and unloading operations.

This project explores a data-driven approach to container-yard organization. A scoring algorithm evaluates feasible stacks for each container and selects the stack with the lowest estimated logistical cost.

The model was developed using Python and simulated yard/container data provided through Excel files. Its performance was assessed by comparing optimized placement with a random allocation baseline.

## Business Problem

The placement of a container is not simply a matter of finding an available space. A suitable location must account for:

- The physical capacity and maximum stacking height of each stack.
- Container weight and stability requirements.
- Import/export zones and operational compatibility.
- Reefer and hazardous-container restrictions.
- Vessel voyage and shipping-line grouping.
- Expected departure dates and container accessibility.
- The distance travelled by Rubber-Tyred Gantry cranes (RTGs).
- The risk of re-handling containers to access another container.

The objective is to find a placement strategy that respects mandatory constraints while reducing the overall operational effort.

## Objectives

- Model the structure of a port yard and the characteristics of incoming containers.
- Define operational constraints that determine whether a stack is eligible.
- Group containers belonging to the same voyage whenever possible.
- Anticipate departure dates to improve container accessibility.
- Reduce RTG travel distance and estimated handling time.
- Minimize re-handling operations.
- Compare optimized placement against a random allocation baseline.
- Evaluate the quality of container grouping using stack-purity indicators.

## Input Data

The simulation uses two main Excel input files.

| Input file | Description |
|---|---|
| `yard_structure_generated.xlsx` | Yard layout, zones, blocks, stack identifiers, coordinates, capacities, and restrictions |
| `containers_pool.xlsx` | Container characteristics, voyage identifiers, arrival/departure dates, shipping lines, weight, and container type |

### Yard structure

The yard dataset describes the physical storage environment, including zones and blocks, stack identifiers and coordinates, maximum stack height and capacity, zone-specific restrictions, and reefer-compatible or restricted areas.

### Container pool

The container dataset contains the information required to determine an appropriate storage location, including container identifier, voyage identifier (`voyage_id`), container type (for example, reefer), weight, import/export status, arrival and expected departure dates, shipping line, and other operational attributes.

The project uses simulated or prepared input data for experimentation. The report does not describe a live connection to a terminal operating system.

## Operational Constraints

The algorithm checks operational feasibility before assigning a container to a stack.

1. **Stack capacity and maximum height:** reject placements that exceed the maximum permitted stack height or available capacity.
2. **Maximum number of full containers:** respect the allowed number of full containers in a stack for stability and operational reasons.
3. **Grouping by voyage:** group containers sharing the same `voyage_id` in the same stack or nearby compatible stacks whenever possible. A stack pre-assigned to another voyage can be rejected.
4. **Import/export separation:** assign import and export containers to compatible areas.
5. **Departure-date anticipation:** keep containers with earlier departure dates accessible; reject or penalize placements that block containers scheduled to depart sooner.
6. **Re-handling reduction:** discourage placements likely to require moving other containers before retrieval.
7. **Zone and block capacity:** respect the capacity of each zone and block.
8. **Distance minimization:** consider the distance between the RTG's current position and a candidate stack, using yard coordinates and an estimated movement/handling model.
9. **Container-specific restrictions:**
   - **Reefers:** require stacks with the necessary electrical connections.
   - **Hazardous containers:** must respect restricted-area and separation rules.
   - **Heavy containers:** must be placed below lighter containers according to the heavy-on-light stability rule.

These checks distinguish hard constraints, which make a placement infeasible, from soft criteria, which influence the score of an otherwise feasible stack.

## Optimization Methodology

The solution follows a sequential placement process:

```text
      Yard structure + Container pool
                    |
                    v
           Read Excel input files
                    |
                    v
          Clean and prepare data
                    |
                    v
       Initialize yard and stack states
                    |
                    v
       Process containers sequentially
                    |
                    v
        Identify candidate stacks
                    |
                    v
        Apply hard operational rules
                    |
                    v
      Calculate score for each feasible
               candidate stack
                    |
                    v
        Select the stack with the
              lowest score
                    |
                    v
        Update yard and RTG state
                    |
                    v
       Validate final yard allocation
                    |
                    v
       Compare with random allocation
                    |
                    v
       Analyze KPIs and visualizations
```

For each container, the algorithm evaluates available candidate stacks. Stacks that violate critical constraints are discarded. A score is calculated for each remaining candidate, and the stack with the lowest score is selected.

After placement, the yard state is updated before processing the next container. This allows later decisions to account for current stack occupancy and the updated RTG position.

## Scoring Algorithm

The core of the solution is a weighted scoring function. It estimates the logistical cost of assigning container \(C\) to stack \(P\):

\[
Score(P,C)=\sum_{i=1}^{n} w_i \cdot criterion_i(P,C)
\]

Where \(w_i\) is the weight assigned to a criterion and \(criterion_i(P,C)\) represents its contribution to the placement cost.

The algorithm minimizes the total score.

| Criterion | Scoring principle |
|---|---|
| Voyage grouping | Reward stacks that already contain containers from the same voyage |
| Shipping-line consistency | Favor compatible grouping |
| Departure-date grouping | Favor coherent departure schedules |
| Distance | Penalize longer RTG movements and estimated handling time |
| Stack occupancy | Consider capacity and avoid unsuitable saturation |
| Weight and stability | Enforce safe stacking order |
| Re-handling risk | Penalize placements that may block containers needed earlier |

The scoring function combines positive penalties with negative bonuses. A negative contribution represents an advantage, such as placing a container alongside others from the same voyage.

### Hard constraints and stack selection

If a stack violates a critical constraint, it is rejected by assigning an infinite score:

\[
Score(P,C)=+\infty
\]

Otherwise, the container is assigned to the feasible stack with the minimum score.

When two candidate stacks have the same score, the tie-breaking rules prioritize:

1. The stack containing the largest number of containers from the same voyage.
2. The more occupied stack, where appropriate.
3. The closest stack based on distance.

This approach balances logistical efficiency with grouping consistency.

## Simulation Workflow

1. **Read and prepare input data:** Load the yard structure and container pool from Excel, select relevant columns, and prepare the data structures used by the algorithm.
2. **Initialize the yard:** Create the initial state of each stack, including capacity, zone, restrictions, current occupancy, and existing containers.
3. **Configure scoring parameters:** Define the weights and penalties associated with distance, voyage grouping, weight, occupancy, and other criteria.
4. **Evaluate candidate stacks:** For each container, check hard constraints and calculate the score of every feasible stack.
5. **Select the destination:** Choose the stack with the lowest score and apply tie-breaking rules if necessary.
6. **Update the yard state:** Update stack height, occupancy, number of full containers, top-container weight, and RTG position.
7. **Validate and evaluate:** Check the resulting yard allocation, estimate re-handling operations, calculate grouping purity, and compare the optimized scenario with random placement.

## Results

The optimized placement strategy was compared with a random allocation baseline using the same simulation context.

| Performance indicator | Random allocation | Optimized allocation |
|---|---:|---:|
| RTG travel distance | Nearly 30,000 m | Less than 5,000 m |
| Total handling time | Baseline | Approximately 60% lower |
| Re-handling operations | More than 250 | Almost eliminated |
| Stack grouping purity | Generally low and dispersed | Majority of stacks reach 100% purity |

### RTG travel distance

The optimized strategy reduced the simulated RTG travel distance to less than **5,000 metres**, compared with nearly **30,000 metres** for random allocation.

### Handling time

The simulation showed an estimated reduction of approximately **60% in total handling time** compared with the random placement scenario. This result is based on the handling-time assumptions and movement model used in the simulation; it should not be interpreted as a measured improvement in live terminal operations.

### Re-handling operations

The optimized allocation almost eliminated re-handling operations in the simulated scenario, whereas random allocation generated more than **250**. This improvement is associated with departure-date anticipation, stack grouping, and the prevention of placements that would block containers scheduled for earlier retrieval.

### Stack grouping purity

Stack purity measures the proportion of containers in a stack that belong to the same voyage. The optimized approach achieved 100% purity in the majority of stacks, while random allocation produced more mixed stacks with lower and more dispersed purity.

### Overall interpretation

The simulation indicates that a constraint-aware scoring strategy can produce a more coherent yard layout than random allocation. It can reduce estimated equipment movements, improve voyage-based grouping, and limit avoidable re-handling.

These results demonstrate the potential of the approach in a simulated environment. Operational deployment would require validation with real terminal data, operational rules, and domain experts.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming language | Python |
| Data manipulation | Pandas |
| Numerical computation | NumPy |
| Data visualization | Matplotlib |
| Input data | Microsoft Excel |
| Optimization approach | Custom weighted scoring algorithm |
| Simulation | Python-based yard and container allocation simulation |

## Repository Structure

The following is a suggested structure. Adapt the names to match the actual files in your GitHub repository.

```text
container-yard-optimization/
│
├── data/
│   ├── yard_structure_generated.xlsx
│   └── containers_pool.xlsx
│
├── notebooks/
│   └── ...
│
├── src/
│   └── ...
│
├── results/
│   └── ...
│
├── docs/
│   └── Rapport_placement_conteneurs.pdf
│
├── requirements.txt
└── README.md
```

- `data/`: prepared yard structure and container-pool input files, if authorized for sharing.
- `notebooks/`: experimentation, analysis, and simulation notebooks, if included.
- `src/`: Python implementation of the placement and scoring logic, if organized as source modules.
- `results/`: simulation outputs and visualizations, if included.
- `docs/`: the complete internship report.

## Installation

### Prerequisites

- Python 3.9 or a compatible version for the project's dependencies.
- Git.
- The project repository cloned to your local machine.

### 1. Clone the repository

```bash
git clone https://github.com/abdouu9/Port-Container-Yard-Optimization.git
cd Port-Container-Yard-Optimization
```

Replace the URL and directory name with your actual GitHub repository details.

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

If the repository contains a `requirements.txt` file:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Otherwise, install the libraries required by the implementation:

```bash
pip install pandas numpy matplotlib openpyxl
```

## Running the Project

The exact entry point depends on how the Python files or notebooks are organized in the repository.

### Run a notebook

Open the project notebook in VS Code or Jupyter, select the Python environment where the dependencies are installed, and execute the cells in order.

### Run a Python script

If the repository includes a standalone script for the placement simulation, execute it from the project root. For example:

```bash
python src/main.py
```

Replace `src/main.py` with the actual entry-point path in your repository.

Ensure that the two Excel input files are available at the paths expected by the code before running the simulation.

## Limitations and Future Improvements

This project is a simulation-based proof of concept. Several extensions would be necessary before considering operational use.

- **Real operational data:** Validate the approach using historical and live yard data, including actual equipment movements and terminal operating constraints.
- **Dynamic arrivals and departures:** Recalculate placements as new containers arrive, vessel schedules change, or operational disruptions occur.
- **Advanced optimization:** Compare the scoring heuristic with mathematical programming, genetic algorithms, and other optimization methods.
- **Predictive placement:** Explore machine-learning models that recommend suitable stacks using container attributes and historical placement decisions.
- **Operational integration:** Connect the decision-support process to terminal systems, subject to data access, system compatibility, and operational validation.
- **Robust evaluation:** Test the approach across different yard configurations, container volumes, vessel schedules, and operational scenarios.

## Detailed Report

The complete internship report documents the business context, yard and container data, operational constraints, scoring methodology, implementation steps, simulation examples, and comparative results.

**[Read the complete project report (PDF)](docs/Rapport_placement_conteneurs.pdf)**

Update the relative path if the PDF is stored under a different folder or filename in your repository.

## Project Information

- **Project:** Container Yard Stacking and Placement Optimization
- **Host organization:** Marsa Maroc
- **Department:** Information Systems Department
- **Internship:** End-of-year internship
- **Academic year:** 2024–2025
- **Author:** Abdelkader Arras
- **Supervisor:** M. Nouamane Dahhak

---

*This project was developed as an academic internship proof of concept to explore how data processing and heuristic optimization can support container-yard planning and port logistics.*
