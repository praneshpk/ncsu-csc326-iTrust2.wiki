## 9.1 Preconditions
The iTrust2 HCP has authenticated themselves in the iTrust2 Medical Records system

## 9.2 Main Flow
An HCP adds a new prescription [S1] and, if desired, associates it with an office visit [S2]. A success message is presented and the action is logged. 

The patient should be to view their current and past prescriptions and information about the prescription.

The administrator should be able to update the list of NDCs in the system.

The system should be able to handle the addition of 10-15 new NDCs for demonstration purposes.

## 9.3 Sub-flows
* [S1] An HCP enters the name of the prescription in a text field, the dosage in milligrams, the start date of the prescription, end date, and the number of renewals during that time frame. The HCP selects the National Drug Code (NDC) from a dropdown and submits the prescription
* [S2] An HCP selects the office visit to associate the prescription with from a dropdown

## 9.4 Alternative Flows
* [E1] An error message is displayed describing which entries do not conform to the appropriate data formats
## 9.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 900 | HCP creates a prescription | HCP | Patient | Create | Yes |
| 901 | HCP associates prescription to office visit | HCP | Patient | Edit | Yes |
| 910 | Patient views their prescription | Patient | HCP | View | Yes |

## 9.6 Data Format
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|