# Digital Controller – Truth Table and Logic Specification

## 1. Objective 
The objective of this document is to prepare the truth table for the SWYNEX Technologies Digital Controller as part of Task 1 – Specify Logic.

## 2. Input and Output Signals

| Signal | Description |
|---|---|
| Reset | Reset control input |
| Enable | Controller enable input |
| Input_A | First data input |
| Input_B | Second data input |
| Output_Y | Controller output |

## 3. Truth Table

Four binary inputs produce 16 possible input combinations.

| Test Case | Reset | Enable | Input_A | Input_B | Output_Y |
|---|---:|---:|---:|---:|---|
| T01 | 0 | 0 | 0 | 0 | Pending |
| T02 | 0 | 0 | 0 | 1 | Pending |
| T03 | 0 | 0 | 1 | 0 | Pending |
| T04 | 0 | 0 | 1 | 1 | Pending |
| T05 | 0 | 1 | 0 | 0 | Pending |
| T06 | 0 | 1 | 0 | 1 | Pending |
| T07 | 0 | 1 | 1 | 0 | Pending |
| T08 | 0 | 1 | 1 | 1 | Pending |
| T09 | 1 | 0 | 0 | 0 | Pending |
| T10 | 1 | 0 | 0 | 1 | Pending |
| T11 | 1 | 0 | 1 | 0 | Pending |
| T12 | 1 | 0 | 1 | 1 | Pending |
| T13 | 1 | 1 | 0 | 0 | Pending |
| T14 | 1 | 1 | 0 | 1 | Pending |
| T15 | 1 | 1 | 1 | 0 | Pending |
| T16 | 1 | 1 | 1 | 1 | Pending |

## 4. Boolean Expression

The final Boolean expression has not yet been confirmed.

It will be derived from the official SWYNEX task requirements and supplied input data.

## 5. Verification

The following steps will be performed:

1. Review the official task specification.
2. Analyse the supplied practice data.
3. Determine the expected output for all input combinations.
4. Derive the Boolean expression.
5. Verify the truth table against the official data.

## 6. Conclusion

This document provides the initial truth table structure for the Digital Controller. Output values and the final Boolean expression will be completed after verification using the official project files.
