## 9.1 Preconditions
An HCP, Patient, or Admin is a registered user of the iTrust2 Medical Records system. The user has authenticated themselves in the iTrust2 Medical Records system.

## 9.2 Main Flow
An HCP can add a new prescription [S1] and, if desired, associate it with an office visit [S2].

The patient should be to view their current and past prescriptions and information about the prescription.

The administrator should be able to update the list of NDCs in the system.

## 9.3 Sub-flows
* [S1] An HCP enters the name of the prescription from a searchable dropdown, the dosage in milligrams, the start date of the prescription, end date, the number of renewals during that time frame, and the patient that it is for and submits the prescription [E1]. A success message is displayed.
* [S2] An HCP selects the office visit to associate the prescription with from a dropdown

## 9.4 Alternative Flows
* [E1] An error message is displayed describing which entries do not conform to the appropriate data formats.

## 9.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 900 | HCP creates a prescription | HCP | Patient | Create | Yes |
| 901 | HCP associates prescription to office visit | HCP | Patient | Edit | Yes |
| 902 | Patient views their prescription | Patient | HCP | View | Yes |
| 903 | An admin updates the list of NDCs in iTrust2 | Admin | None | Edit | No |
| 910 | An HCP renews a prescription for a patient | HCP | Patient | Edit | Yes |

## 9.6 Data Format
### HCP
| Field | Format |
|-------|-------|
|Name | String (pre-determined from dropdown) |
|Dosage | Integer (miligrams) **greater than 0**|
|Start date| MM/DD/YYYY|
|End date | MM/DD/YYYY|
|Number of renewals| Non-negative integer (handled without user input) |

### Admin
| Field | Format |
|-------|-------|
|Code| ####-####-## |
|Name| String|

## 9.7 Acceptance Scenarios
Assuming the health metrics / office visit for each scenario has already been created as per [UC8](https://github.ncsu.edu/engr-csc326-staff/iTrust2-v1/wiki/uc8)

**Scenario 1: Add a new prescription in an office visit for a 4-month-old office visit for a headache**

HCP Shelly Vang authenticates into iTrust2. Dr. Vang selects office visit from 10/1/2017 for Brynn McClain. Dr. Vang selects `Tylenol` from dropdown, dosage as `100`mg, start date as `10/1/2017`, end date as `1/1/2018`. The system displays a message that the prescription was added successfully.

**Scenario 2: Add a new prescription for a 2-year-old office visit for strep throat**

HCP Shelly Vang authenticates into iTrust2. Dr. Vang selects to prescribe medication for Caldwell Hudson. Dr. Vang selects `Amoxicillin` from dropdown, dosage as `200`mg, start date as `10/28/2017`, end date as `11/28/2017`. The system displays a message that the prescription was added successfully.


**Scenario 3: Add a new prescription during an office visit for a 20-year-old office visit for existential dread**

HCP Shelly Vang authenticates into iTrust2. Dr. Vang selects office visit from 10/25/2017 for Daria Griffin. Dr. Vang selects `Vallium` from dropdown, dosage as `1500`mg, start date as `10/25/2017`, end date as `10/25/2020`. The system displays a message that the prescription was added successfully.
