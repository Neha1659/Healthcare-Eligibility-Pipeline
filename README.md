# Healthcare Eligibility Ingestion Pipeline

This project implements a configuration-driven data ingestion pipeline
to normalize healthcare eligibility files from multiple partners.

## Files Included
- Healthcare_Eligibility_Pipeline_<YourName>.ipynb
- partner_config.py
- README.md

## How to Run the Pipeline
1. Open the Jupyter notebook
2. Run all cells from top to bottom
3. Sample partner files are generated programmatically for reproducibility

## Configuration
Partner-specific ingestion rules are defined in `partner_config.py`.
The configuration specifies:
- File delimiters
- Column mappings
- Date formats
- Partner identifiers

## Adding a New Partner
To onboard a new partner:
1. Add a new entry to `PARTNER_CONFIG` in `partner_config.py`
2. Specify delimiter, column mappings, and date format
3. No changes to pipeline logic are required

This design ensures scalability and maintainability.

## Dependencies

The pipeline requires the following Python packages:

- pandas

If running locally, install dependencies using:

```bash
pip install pandas ## Dependencies

