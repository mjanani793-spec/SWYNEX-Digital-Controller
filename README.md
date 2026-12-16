# SWYNEX-Digital-Controller
VLSI Design Internship - Task1: Digital Controller Logic Specification and Validation



SWYNEX Technologies – Digital Controller

VLSI Design Internship | Task 1: Specify Logic

1. Project Introduction

This project is part of the VLSI Design Internship at SWYNEX Technologies. It focuses on developing a clear digital logic specification for a simulated Digital Controller using the provided practice data and project requirements.

The primary objective is to identify input-output relationships, establish design assumptions, derive Boolean logic, construct a truth table, and verify the specified controller behaviour through structured validation.

This project is intended for digital logic learning, specification development, and simulation-based verification.

2. Digital Controller Specification

The proposed controller consists of four input signals and one output signal.

Signal| Description
R| Reset
E| Enable
A| Input A
B| Input B
Y| Output

Boolean Expression

The initial Boolean expression inferred from the reference practice records is:

Y = NOT(R) AND E AND A AND B

Boolean algebra representation:

Y = R' · E · A · B

According to this initial interpretation, the output becomes HIGH only when Reset is LOW and Enable, Input A, and Input B are HIGH.

This expression will be checked against the official supplied dataset before final verification.

3. Design Assumptions

The initial design specification considers the following assumptions:

- Reset is treated as an active-HIGH signal.
- Enable is treated as an active-HIGH signal.
- Input A and Input B accept binary values (0 and 1).
- When Reset is HIGH, the expected output is LOW.
- When Enable is LOW, the expected output is LOW.
- No clock signal or clock-frequency information is identified in the available practice records.
- The initial model is therefore treated as combinational logic.
- Missing and invalid input values are identified during validation.

These assumptions will be reviewed against the official task brief and supplied input files.

4. Tools and Technologies

The project may use the following tools, depending on the official task requirements and mobile accessibility:

- GitHub: Project hosting and version control.
- Markdown: Technical documentation.
- CSV: Dataset organization and validation records.
- Python: Boolean logic implementation and test execution.
- Google Sheets: Viewing and analysing CSV data.
- Online Python Environment: Running and testing the logic model.

5. Repository Structure

SWYNEX-Digital-Controller/
│
├── Documents/
│   ├── design-assumptions.md
│   ├── truth-table.md
│   └── change-log.md
│
├── Original_Inputs/
│   ├── data-dictionary.csv
│   ├── practice-data.csv
│   └── validation-template.csv
│
├── Working/
│   ├── practice-data.csv
│   └── validation-results.csv
│
├── Evidence/
│   ├── test-case-01.png
│   ├── test-case-02.png
│   └── test-case-03.png
│
├── digital-controller.py
│
└── README.md

The final repository structure will be updated according to the actual supplied files and completed project activities.

6. Validation Methodology

The controller will be evaluated using the supplied practice records and additional input-validation scenarios.

Test Case| Validation Objective
T01| Verify normal binary input operation
T02| Identify missing input values
T03| Detect invalid or out-of-range input values

The expected and observed outputs will be compared and documented in the validation results file.

Execution screenshots and relevant test outputs will be maintained as project evidence after actual testing.

7. Execution Procedure

1. Review the supplied task requirements and input dataset.
2. Examine the input signals and expected output values.
3. Develop the Boolean logic expression.
4. Construct the truth table.
5. Implement the logic using Python.
6. Execute the test cases in a Python environment.
7. Compare the observed outputs with the expected outputs.
8. Record validation results.
9. Organize the final documentation and evidence.

8. Project Limitations

- The initial implementation focuses on software-based logic specification and validation.
- Physical hardware implementation is not included in the current scope.
- Clock frequency and sequential timing requirements are not established by the available practice records.
- Reset timing characteristics require further specification.
- Electrical characteristics and hardware interfacing are outside the initial scope.
- Invalid-input handling is treated as a validation policy unless otherwise specified in the official requirements.

9. Conclusion

This project demonstrates the development of a structured digital controller specification through input analysis, Boolean logic derivation, truth table preparation, and validation planning.

It emphasizes logical reasoning, technical documentation, input verification, and systematic testing as essential steps in digital design development.

Organization: SWYNEX Technologies
Internship Domain: VLSI Design
Task: Specify Logic
Project: Digital Controller
Project Type: Simulation-Based Digital Logic Practice
