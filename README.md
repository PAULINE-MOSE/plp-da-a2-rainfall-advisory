# Rainfall Analysis and Planting Advisory for Five Kenyan Counties

## Project summary
This project analyses monthly rainfall for Nairobi, Nakuru, Kisumu, Mombasa and Machakos using Python and NumPy. It cleans the raw Machakos readings (two invalid entries are imputed with the rounded average of 68 mm), calculates annual totals, monthly averages, wettest months, dry months and the best two-month planting window for each county, and exports the results to `rainfall_summary.csv`.

## How to run
1. Click the Colab link below (or download the repository and open `rainfall_analysis.ipynb` in Jupyter).
2. Install the dependency with `pip install -r requirements.txt` if running locally.
3. Choose **Runtime → Run all** (Colab) or **Kernel → Restart & Run All** (Jupyter).

[Open in Google Colab](https://colab.research.google.com/github/PAULINE-MOSE/plp-da-a2-rainfall-advisory/blob/main/rainfall_analysis.ipynb)

## Planting Advisory
- Plant in April-May in Nairobi (395 mm), Nakuru (265 mm), Kisumu (420 mm) and Mombasa (390 mm), the two consecutive months with the highest combined rainfall in each county.
- Plant in November-December in Machakos (278 mm), the driest county at 811 mm a year, with six dry months, and treat its figures as provisional because two readings were imputed.
- Rainfall alone does not guarantee success, so check crop water needs, soil conditions, local planting calendars and seasonal forecasts before planting.
