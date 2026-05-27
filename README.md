# Conference Location Optimization using Alteryx

## Business Problem
This project focuses on identifying the optimal city for hosting a company-wide conference using data-driven optimization techniques. The objective was to minimize overall organizational travel cost, employee travel time, and productivity loss while balancing accessibility and logistical feasibility across multiple employee office locations within the United States.

## Work Performed
The project involved building an end-to-end Alteryx workflow integrating employee office data, flight route information, airfare data, travel duration analysis, and employee bill-rate calculations. Time-zone normalization, flight duration standardization, route mapping, and cost aggregation logic were implemented to estimate the true financial impact of conference travel. AI-assisted transformations were used for data preparation, time conversion validation, and automated insight generation. The workflow calculated combined airfare and productivity-loss costs for employees traveling from different office locations to candidate conference cities and ranked destinations based on total organizational impact.

An independent Python-based validation was also performed separately to verify the optimization logic and results produced by the Alteryx workflow. Both approaches identified the same optimal conference location, strengthening confidence in the robustness and reproducibility of the analysis.

## Repository Contents

- `Alteryx Workflow.yxmd`  
  Complete Alteryx workflow containing preprocessing, transformation, optimization, and aggregation logic.

- `Datathon presentation.pptx`  
  Final presentation summarizing methodology, workflow logic, optimization criteria, and findings.

- `RSM Datathon Use Case Summary.pdf`  
  Original datathon problem statement and business requirements.

- `RSM Tax Employee dataset.xlsx`  
  Employee office and bill-rate dataset used for cost and productivity impact calculations.

- `us_flight_data_latest_clean.xlsx`  
  Cleaned flight dataset containing routes, durations, and airfare information used in optimization analysis.

## Tools & Technologies
- Alteryx
- Python
- Excel
- Data Transformation
- Optimization Modeling
- Cost Analysis
- Travel Analytics
- AI-Assisted Data Processing

## Note
This project was completed as part of a datathon focused on solving a real-world operational optimization problem using analytics workflows and AI-assisted data preparation techniques.
