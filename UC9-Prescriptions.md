## 9.1 Preconditions
An HCP, Patient, or Admin is a registered user of the iTrust2 Medical Records system. The user has authenticated themselves in the iTrust2 Medical Records system.

## 9.2 Main Flow
An HCP can add a new prescription [S1] and, if desired, associate it with an office visit [S2].

The patient should be to view their current and past prescriptions and information about the prescription.

The administrator should be able to update the list of NDCs in the system.

## 9.3 Sub-flows
* [S1] An HCP enters the name of the prescription in a text field, the dosage in milligrams, the start date of the prescription, end date, the number of renewals during that time frame, and the patient that it is for. The HCP selects the National Drug Code (NDC) from a searchable dropdown and submits the prescription [A1]. A success message is displayed.
* [S2] An HCP selects the office visit to associate the prescription with from a dropdown

## 9.4 Alternative Flows
* [A1] An error message is displayed describing which entries do not conform to the appropriate data formats.

## 9.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 900 | HCP creates a prescription | HCP | Patient | Create | Yes |
| 901 | HCP associates prescription to office visit | HCP | Patient | Edit | Yes |
| 902 | Patient views their prescription | Patient | HCP | View | Yes |
| 903 | An admin updates the list of prescriptions in iTrust2 | Admin | None | Edit | No |

## 9.6 Data Format
| Field | Format |
|-------|-------|
|Name | String |
|Dosage | Integer (miligrams) **greater than 0**|
|Start date| MM/DD/YYYY|
|End date | MM/DD/YYYY|
|Number of renewals| Non-negative integer (handled without user input) |
|NDC Code | 10 digit, 3 segmented code: XXXXX-XXX-XX|
