## 1.1 Preconditions
The iTrust2 HCP has authenticated themselves in the iTrust2 Medical Records system.

## 1.2 Main Flow
An HCP navigates to the Document Office Visit form and selects a patient. The HCP can update the selected patients demographics [E1][S1] if they choose.<br>
<br>
The HCP enters health metrics appropriate for the age of the patient: under 3 years [S2], between 3 years and under 12 years [S3], and 12 and over [S4]. All ages are calculated as calendar years between the date of the office visit and the patient’s birthdate. The HCP can edit the basic health metrics. For creating or editing an office visit, the HCP enters the appropriate information and submits. A success message is displayed and the HCP sees the saved information.<br>
<br>
The patient can view the basic health metrics recorded for an office visit.<br>
<br>
## 1.3 Sub-flows
 * [S1] The HCP enters the patient's first name, last name, preferred name (optional), father's username (optional), mother's username (optional), email address, address, city, state, zip code, phone number, date of birth, blood type, ethnicity, and gender in the corresponding fields.<br><br>
 * [S2] If the patient is under three calendar years of age, the HCP enters the length, weight, head circumference, and household smoking status [S4][E2].<br><br>
 * [S3] If the patient is three calendar years of age or older and under 12 calendar years of age, the HCP enters the height, weight, blood pressure, and household smoking status [S4][E2].<br><br>
 * [S4] If the patient is 12 calendar years of age or older, the HCP enters the height, weight, blood pressure, household smoking status [S4], patient smoking status [S5], high density lipoproteins (HDL) cholesterol, low density lipoproteins (LDL) cholesterol, and triglycerides [E2].<br><br>
 * [S5] The HCP selects one of the following menu options to specify the smoking status of household members: 1 - non-smoking household, 2 - outdoor smokers, 3 - indoor smokers.<br><br>
 * [S6] The HCP selects one of the following menu options to specify the smoking status of the patient: 1 - Never smoker; 2 - Former smoker; 3 - Current some days smoker; 4 - Current every day smoker; 5 - Smoker, current status unknown; 9 - unknown if ever smoked.<br>
<br>
## 1.4 Alternative Flows
 * [E1] No patients exist in the system, so no demographics or office visits can be documented.<br>
 * [E2] An error message is displayed describing which entries do not conform to the appropriate data formats<br>

## 1.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1200 | HCP updates a user's demographics | HCP | Patient | Edit | Yes |
| 1201 | HCP logs an office visit for the patient | HCP | Patient | Create| Yes |

## 1.6 Data Format