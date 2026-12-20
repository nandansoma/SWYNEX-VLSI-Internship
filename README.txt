SWYNEX Technologies – VLSI Design Internship

Task 01 – Specify Logic

1. Project Overview
Project Name: Simulated Digital Controller
The objective of this task is to specify and validate the Boolean logic of a simulated digital controller using the supplied practice dataset.

2. Tools Used
- Microsoft Excel – Truth table and validation.
- Microsoft Paint – Evidence screenshots.
- Windows File Explorer – File organization.

3. Input Dataset
Original input file: practice-data.csv
The dataset contains 16 records and six fields:
- case_id
- reset
- enable
- input_a
- input_b
- expected_output

4. Boolean Logic

The verified Boolean expression is:

Y=NOT(reset)AND enable AND input_a AND input_b

The output is 1 only when reset = 0 and all other inputs are 1.
Otherwise, the output is 0 for valid binary inputs.

5. Clock and Reset Assumptions
- Clock: Not specified.
- Logic Type: Combinational.
- Reset Type: Active-high (assumed from Boolean expression).
- Reset Behavior: Output forced to 0.
- Reset Timing: Not specified (synchronous/asynchronous).

6. Validation

Three validation cases were performed:

T01 – Normal Input:
Expected output: 1.
Observed output: 1.
Result: PASS.

T02 – Missing Input:
Expected result: INVALID – missing input.
Observed result: INVALID – missing input.
Result: PASS.

T03 – Constraint Violation:
An input value of 2 was used instead of a valid binary value.
Expected result: INVALID – constraint violation.
Observed result: INVALID – constraint violation.
Result: PASS.

Evidence screenshots are saved separately in the project folder.

7. Limitations

- Clock behavior is not specified.
- Reset timing is not specified.
- Validation was performed using Excel formulas.
- No physical hardware implementation or HDL simulation was performed.
- Missing and invalid inputs are rejected by the additional validation checks.

8. Original-to-Output Workflow

1. Opened the original practice-data.csv.
2. Created practice_data_working.xlsx.
3. Prepared the 16-row truth table.
4. Documented clock and reset assumptions.
5. Created VALIDATION_RESULTS.xlsx using the supplied validation template.
6. Performed three validation tests.
7. Saved evidence screenshots for all tests.
8. Prepared this README documentation.

9. Conclusion

The Boolean expression was verified against all 16 supplied practice records. Three additional validation scenarios were performed, including normal input, missing input and constraint violation. The results and evidence were documented.