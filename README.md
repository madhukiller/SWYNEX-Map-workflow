
# SWYNEX Internship - Task 1
## Lead Routing Workflow

### 1. Project Overview
This project demonstrates a simulated lead routing workflow.
It processes fictional lead records and assigns sales owners
based on lead segment and status.

### 2. Objective
- Define lead routing states.
- Define sales owner assignment rules.
- Process practice lead records.
- Validate normal, missing and invalid inputs.
- Generate a workflow map and output files.

### 3. Tools Used
- Python
- Google Colab
- Pandas
- Graphviz
- CSV and JSON

### 4. Input Files
- practice-data.csv
- data-dictionary.csv
- mock-input.json
- validation-template.csv

The practice dataset contains 24 fictional records.

### 5. Owner Assignment Rules

| Segment | Assigned Owner |
|---|---|
| Small business | SMB Sales Team |
| Mid-market | Mid-Market Sales Team |
| Enterprise | Enterprise Sales Team |

### 6. Status Rules

| Status | Action |
|---|---|
| Open | Assigned to sales team |
| Pending | Waiting for follow-up |
| Closed | Lead completed |

### 7. Validation Rules
- Segment must be a recognized segment.
- Status must be open, pending or closed.
- Attempt must be an integer from 1 to 3.
- Missing segment is rejected.

### 8. Validation Results

| Test | Description | Expected Result |
|---|---|---|
| T01 | Normal input | Correct owner assignment |
| T02 | Missing segment | Invalid input |
| T03 | Attempt value 5 | Invalid attempt |

All three tests passed in the observed execution.

### 9. Output Files
- lead_routing_working_input.csv
- lead_routing_output.csv
- lead_routing_validation_results.csv
- lead_routing_workflow.png
- assumptions.txt

### 10. Assumptions
- All practice records are fictional.
- Owner assignment is based on lead segment.
- Open leads are assigned to the relevant sales team.
- Pending leads remain in the follow-up queue.
- Closed leads are marked completed.
- The routing rules are simulated.

### 11. Limitations
- No real CRM integration is implemented.
- Owner assignments use predefined rules.
- No actual sales notifications are sent.
- The current validation logic checks segment, status and attempt.
- The system is intended for demonstration and learning.

### 12. Execution
1. Open the Google Colab notebook.
2. Upload the supplied input files.
3. Execute the Python cells in order.
4. Review the routing output.
5. Review the validation results.
6. View the generated workflow diagram.

### 13. Conclusion
The project successfully demonstrates a simulated
lead routing workflow using Python. It processes
24 practice records, applies predefined routing
rules and passes three validation test cases.
