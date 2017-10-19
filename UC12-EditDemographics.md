## 1.1 Preconditions
An HCP is a registered user of the iTrust2 Medical Records system. The user has authenticated themselves in the iTrust2 Medical Records system. The HCP has begun documenting an office visit for a patient.

## 1.2 Main Flow
The HCP can update the patient's demographics [S1].<br>

## 1.3 Sub-flows
 * [S1] The HCP modifies the patient's first name, last name, preferred name (optional), father's username (optional), mother's username (optional), email address, address, city, state, zip code, phone number, date of birth, blood type, ethnicity, and gender in the corresponding fields [E1].<br><br>

## 1.4 Alternative Flows
 * [E1] An error message is displayed describing which entries of the demographics are not in the correct format.<br>

## 1.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1200 | HCP updates a user's demographics | HCP | Patient | Edit | Yes |

## 1.6 Data Format
[Click for demographics data format.](https://github.ncsu.edu/engr-csc326-staff/iTrust2-v1/wiki/uc4#46-data-format)