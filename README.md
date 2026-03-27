# Quantum Optimization of EV Charging using QUBO

## Overview
This project demonstrates a quantum-inspired approach to optimizing electric vehicle (EV) charging using QUBO.

## Problem Statement
Multiple EVs share limited power. We must decide which EVs charge while minimizing energy usage.

## Approach
Each EV is represented as a binary variable:
0 = not charging, 1 = charging.

## Constraints
- At least 1 EV must charge
- At most 2 EVs can charge

## Objective
Minimize total energy consumption.

## Methodology
- Generate all combinations
- Apply constraints
- Compute cost
- Select optimal solution

## Result
Optimal charging state is selected based on minimum energy cost.

## Tools
- Python
- Google Colab
- Matplotlib

## Future Work
- Use QAOA
- Scale system
- Run on real quantum computers

## Author
Sai Venkat  
EEE  
PVP Siddhartha Institute of Technology
