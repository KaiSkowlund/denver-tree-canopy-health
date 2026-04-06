# Tree Canopy & Mental Health in Denver Neighborhoods

**Tools:** Python, GeoPandas, Pandas, Matplotlib, Census API, CDC PLACES, Denver Open Data  
**Study Area:** Denver, Colorado (78+ neighborhoods)  
**Year:** 2024

---

## Overview

A spatial analysis of the relationship between neighborhood-level tree canopy coverage, poverty rates, and self-reported poor mental health across Denver. The project asks whether green space access is independently associated with mental health outcomes, or whether socioeconomic conditions are the primary driver.

---

## Methods

**Data Sources**
- CDC PLACES — neighborhood-level self-reported poor mental health rates
- U.S. Census API — poverty rates by Census tract
- Denver Open Data — neighborhood boundaries, tree canopy coverage estimates

**Workflow**
1. Retrieved Census tract poverty data via Census API
2. Performed spatial joins aggregating Census tract data to Denver neighborhood boundaries using GeoPandas
3. Merged tree canopy coverage and CDC PLACES mental health rates by neighborhood
4. Ran Pearson correlation analysis and linear regression across all 78+ Denver neighborhoods

---

## Key Findings

| Relationship | Correlation (r) |
|---|---|
| Tree canopy ↔ Poor mental health | -0.60 |
| Poverty rate ↔ Poor mental health | +0.86 |

- Moderate inverse correlation (r = -0.60) between tree canopy coverage and poor mental health rates — neighborhoods with more canopy tend to report better mental health
- Strong positive correlation (r = 0.86) between poverty rate and poor mental health — socioeconomic conditions are a far stronger predictor than canopy alone
- Results suggest green space may play a supplementary role in mental health outcomes, but policy interventions should primarily target socioeconomic conditions rather than canopy as a standalone solution

---

## Repository Contents

- `tree_canopy_mental_health.ipynb` — full analysis notebook with data retrieval, spatial joins, regression, and visualizations
