# Rainfall Analysis and Planting Advisory for Five Kenyan Counties

## Project summary
This project analyses monthly rainfall for Nairobi, Nakuru, Kisumu, Mombasa and Machakos with Python and NumPy. It cleans the raw Machakos readings (two invalid entries are imputed with the rounded average of 68 mm), builds a 5x12 integer array, and calculates annual totals, monthly averages, wettest months, dry months and the best two-month planting window for each county, exported to `rainfall_summary.csv`.

## Key results
| County | Annual rainfall (mm) | Best two-month window | Combined rainfall (mm) |
|---|---:|---|---:|
| Kisumu | 1,371 | April-May | 420 |
| Mombasa | 1,075 | April-May | 390 |
| Nairobi | 1,045 | April-May | 395 |
| Nakuru | 916 | April-May | 265 |
| Machakos | 811 | November-December | 278 |

## How to run
1. Open the notebook in Google Colab or Jupyter, or run it locally after `pip install -r requirements.txt`.
2. Choose **Runtime, Run all** (Colab) or **Kernel, Restart and Run All** (Jupyter).

[Open in Google Colab](https://colab.research.google.com/github/PAULINE-MOSE/plp-da-a2-rainfall-advisory/blob/main/rainfall_analysis.ipynb)

## Planting Advisory
- Plant in April-May in Nairobi (395 mm), Nakuru (265 mm), Kisumu (420 mm) and Mombasa (390 mm), the two consecutive months with the highest combined rainfall in each county.
- Plant in November-December in Machakos (278 mm), the driest county at 811 mm a year, with six dry months, and treat its figures as provisional because two readings were imputed.
- Rainfall alone does not guarantee success, so check crop water needs, soil conditions, local planting calendars and seasonal forecasts before planting.

## Files
| File | Contents |
|---|---|
| `rainfall_analysis.ipynb` | Cleaning function, NumPy analysis, advisory and data-quality notes |
| `rainfall_summary.csv` | One row per county: annual total, wettest month, dry months, planting window |
| `requirements.txt` | numpy |
