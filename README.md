# Fuzzy-Based CPU Scheduling System

A coursework project for **AI312 – Computational Intelligence** that demonstrates how fuzzy logic can support CPU scheduling decisions.

## Overview

In a multitasking operating system, several processes may be waiting for CPU time. This project uses a **Mamdani Fuzzy Inference System** to calculate a scheduling score for each process based on two factors:

- **Process Priority** — how important the process is (range: 0–10).
- **Waiting Time** — how long the process has been waiting (range: 0–100 seconds).

The system produces a **Scheduling Score** between 0 and 100. A higher score indicates a stronger preference for CPU execution.

## How It Works

The fuzzy system follows these stages:

1. **Fuzzification:** Converts crisp input values into membership degrees.
2. **Rule evaluation:** Applies the fuzzy IF–THEN rules using the AND/minimum operator.
3. **Aggregation:** Combines the activated rule outputs using the maximum operator.
4. **Defuzzification:** Uses the centroid method to convert the aggregated fuzzy output into a numerical score.

### Fuzzy Sets

| Variable | Range | Fuzzy sets |
|---|---:|---|
| Process Priority | 0–10 | Low, Medium, High |
| Waiting Time | 0–100 seconds | Short, Medium, Long |
| Scheduling Score | 0–100 | Low, Medium, High |

Triangular membership functions are used for the fuzzy sets.

### Rule Base

The system defines nine IF–THEN rules covering all combinations of the three priority sets and three waiting-time sets. For example:

- IF priority is **Low** AND waiting time is **Short**, THEN score is **Low**.
- IF priority is **Low** AND waiting time is **Long**, THEN score is **High**.
- IF priority is **High** AND waiting time is **Long**, THEN score is **High**.

Giving a higher score to a process that has waited a long time helps reduce the risk of starvation.

## Technologies Used

- Python
- NumPy
- Matplotlib
- scikit-fuzzy

## Repository Contents

- `Fuzzy_Based_CPU_Scheduling_System+test.ipynb` — Jupyter Notebook containing the fuzzy system, example calculation, membership-function plots, and test cases.
- `Fuzzy-Based CPU Scheduling System (1).pdf` — Project report describing the design and fuzzy inference process.

## Run the Notebook

1. Install Python and Jupyter Notebook, or open the notebook in Google Colab.
2. Install the required packages:

   ```bash
   pip install numpy matplotlib scikit-fuzzy
   ```

3. Open `Fuzzy_Based_CPU_Scheduling_System+test.ipynb`.
4. Run the cells in order.

The notebook demonstrates an example using priority `8` and waiting time `80`, and tests additional input combinations.

## Scope and Limitations

This is an educational fuzzy-scheduling design. It demonstrates how process priority and waiting time can be combined into a scheduling score; it is not an implementation integrated into a real operating-system scheduler. Its performance would need to be evaluated against conventional scheduling algorithms using measures such as average waiting time, turnaround time, response time, and fairness before claiming that it improves system performance.

## Academic Context

**Course:** AI312 – Computational Intelligence  
**Project:** Fuzzy-Based CPU Scheduling System
