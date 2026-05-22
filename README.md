# UIO Demand Forecast Streamlit App

This version includes a validation log for excluded categories, removed rows, capped mileage outcomes, missing-rate issues, and other data quality events.

## Key features

- Demand by year/product
- Demand by location
- Demand by location/product
- Partial-year demand factors
- High-mileage capping to the highest available mileage band
- Strict or non-strict missing-rate handling
- Downloadable validation log

## Validation log

The app logs:

- Repeated header rows removed
- Blank product rows removed
- Duplicate product rows removed
- Products in incidence but missing from units
- Products in units but not incidence
- Mileage-band header mismatches
- Cumulative mileage values capped to highest band
- Missing product/mileage-rate combinations excluded

## Strict missing-rate handling

If strict mode is ON, the model stops when rate alignment issues are found.

If strict mode is OFF, the model excludes invalid items and logs what was excluded.

## Partial-year demand factors

Use Demand Year Factor to scale demand for years that are not full years.

- 1.00 = full year
- 0.50 = half year
- 0.25 = quarter year

The factor scales final demand only. It does not change cumulative mileage.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```
