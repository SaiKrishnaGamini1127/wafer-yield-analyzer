# Wafer Yield Analyzer

A small Python project that simulates testing the chips on a wafer,
calculates the yield and draws a wafer map.

**Note:** all data is simulated. The voltage limits are example values.

![Wafer map](wafer_map.png)

## What it does
- Simulates a threshold voltage for 317 chips on a round wafer
- Checks each chip against the limits (0.45 V ± 0.05 V)
- Counts good, too high and too low chips
- Draws a wafer map: green = good, red = too high, blue = too low

## Results
The average stays at 0.45 V. Only the spread changes.

| Spread (V) | Yield |
|---|---|
| 0.02 | 99.1 % |
| 0.03 | 91.5 % |
| 0.05 | 71.3 % |

A larger spread lowers the yield, even when the average is on target.

## How to run it
Open `wafer_yield_analyzer.ipynb` in Google Colab and run the cells.

## Tools
Python, NumPy, Matplotlib, Google Colab

## Author
Sai Krishna Gamini
