# SPBD 2026/27: Battery Energy Savings

Analysis of the metered electricity consumption of 11 residential customers in Portugal:
- **Objective 1:** annual cost under the Simples, Bi-Horária and Tri-Horária tariffs, and customer segmentation
- **Objective 2:** sizing and payback of a home battery under Tri-Horária

## Repository structure

```
notebooks/
  01_exploration.ipynb     data quality, time zone, DST cleaning, gaps, sanity checks
  02_interpolation.ipynb   15-min grid, linear interpolation of the counter, validation
  03_tariffs.ipynb         Objective 1: tariff costs, outage sensitivity, segmentation
  04_battery.ipynb         Objective 2: occupancy check, battery simulation, payback
data/                      input and intermediate Parquet files (not in git)
results/                   result tables (CSV)
results/figures/           figures used in the report (PDF)
ASSUMPTIONS.md             all modelling assumptions and their justification
AI_PROMPTS.md              declaration of AI use and prompts
requirements.txt           Python dependencies
```

## Setup

Tested on Ubuntu (WSL2) with Python 3.12 and Java 17.

```bash
sudo apt install -y openjdk-17-jdk python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Download the readings into `data/`:

```bash
mkdir -p data
curl -sS https://raw.githubusercontent.com/smduarte/sp