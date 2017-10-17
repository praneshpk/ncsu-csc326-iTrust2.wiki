## 1.1 Preconditions
The iTrust2 HCP has authenticated themselves in the iTrust2 Medical Records system.

## 1.2 Main Flow
An HCP navigates to the Document Office Visit form and selects a patient. The HCP can update the selected patients demographics [E1][S1] if they choose.<br>

## 1.3 Sub-flows
 * [S1] The HCP can modify the patient's first name, last name, preferred name (optional), father's username (optional), mother's username (optional), email address, address, city, state, zip code, phone number, date of birth, blood type, ethnicity, and gender in the corresponding fields.<br><br>

## 1.4 Alternative Flows
 * [E1] An error message is displayed describing which entries do not conform to the appropriate data formats for the demographics.<br>

## 1.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1200 | HCP updates a user's demographics | HCP | Patient | Edit | Yes |

## 1.6 Data Format