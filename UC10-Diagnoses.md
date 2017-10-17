## 10.1 Preconditions
An HCP, Patient, or Admin is a registered user of the iTrust2 Medical Records system. The user has authenticated themselves in the iTrust2 Medical Records system. The HCP has begun documenting an office visit for a patient and has filled out the general information and the basic health metrics.

## 10.2 Main Flow
The HCP can enter a diagnosis and the corresponding ICD-10 codes [S1].

A patient can view their current and past diagnosis and ICD-10 codes [S2].

An admin can edit the list of ICD-10 codes in the iTrust2 system [S3].

## 10.3 Sub-flows
 * [S1] The HCP enters a diagnosis and an ICD-10 code and after other information is entered, clicks submit [A1][A2].
 * [S2] A patient selects one of their past office visits and view their diagnosis.
 * [S3] An admin updates the list of ICD-10 codes in the system [A3].

## 10.4 Alternative Flows
 * [A1] The HCP enters an ICD-10 code that does not exist in the system. An error message is displayed.
 * [A2] The HCP doesn't enter an ICD-10 for the office visit. An error message is displayed.
 * [A3] The admin tries to delete all of the ICD-10 codes in the system. An error message is displayed.

## 10.5 Logging

| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1000              | Add a diagnosis | HCP | Patient | Create | Yes |
| 1001              | View a diagnosis | HCP | Patient | View | No|
| 1002              | View a diagnosis | Patient | HCP | View | Yes |
| 1003              | Update IDC-10 codes | Admin | none | Update | No |

## 10.6 Data Format

ICD-10-CM Diagnoses Codes: <br/>
3–7 digits<br/>
Digit 1 is alpha<br/>
Digit 2 is numeric<br/>
Digits 3–7 are alpha or numeric (alpha digits are not case sensitive)<br/>
Decimal is after third digit <br/>
Examples: <br/>
• A78 – Q fever <br/>
• A69.21 – Meningitis due to Lyme disease <br/>
• S52.131a – Displaced fracture of neck of right radius, initial encounter for closed fracture<br/><br/>

Taken from [here.](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&ved=0ahUKEwjomZC0rvbWAhXJbSYKHYbaBIIQFggqMAE&url=https%3A%2F%2Fwww.cms.gov%2FMedicare%2FCoding%2FICD10%2Fdownloads%2FICD-10Overview.pdf&usg=AOvVaw2WX6e8poxe-N5EBfHZYUNi)