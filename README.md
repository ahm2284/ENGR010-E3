# ENGR010-E3

# Engineering Assignment 3 – Stirred Tanks

This project calculates the amount of saturated salt solution needed to achieve a target concentration in a stirred‑tank system. Using chemistry dilution principles, unit conversions, and Python functions, the assignment determines stock solution requirements for various scenarios.


## Objective
Determine:
- Total liquid volume required for production
- Liters of saturated salt solution needed for a target sodium concentration
- A reusable function to compute solution requirements for any number of cans and concentrations
- A reduced‑salt version of the function
- Results for multiple test cases

## Workflow Summary

### 1. Total Volume
- 10,000 cans × 19 oz each  
- Converted to liters using:  
  **1 oz = 0.0295735 L**  
- Total volume: **5618.965 L**

### 2. Liters of Solution Needed
- Uses dilution equation:  
  **m₁v₁ = m₂v₂**  
- Computes concentration in liters, then solves for required stock solution volume  
- Result: **117.87 L** of saturated salt solution

### 3. Salt Functions
Two functions created:
- `saltFunction(cans, concentration)`  
- `saltFunctionLess(cans, concentration)` → 1/3 less salt  
Both compute required stock solution using unit conversions and dilution logic.

### 4. Results & Loop
A loop evaluates multiple scenarios:
- `[10000, 700] → 117.87 L`
- `[5000, 480] → 40.15 L`
- `[8500, 670] → 95.81 L`

## Key Findings
- Unit consistency is essential for correct dilution calculations.
- The function generalizes well for different can counts and target concentrations.
- Reduced‑salt version behaves as expected using a 2/3 multiplier.

## Sources
- https://www.engineeringtoolbox.com/dilution-mixing-d_2195.html  
- https://www.aqua-calc.com/convert/volume/ounce-to-liter

