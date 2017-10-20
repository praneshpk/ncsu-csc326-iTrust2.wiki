## 10.1 Preconditions
An HCP, Patient, or Admin is a registered user of the iTrust2 Medical Records system. The user has authenticated themselves in the iTrust2 Medical Records system. The HCP has begun documenting an office visit for a patient and has filled out the general information and the basic health metrics.

## 10.2 Main Flow
The HCP has the option to enter a diagnosis and the corresponding ICD-10 codes [S1].

A patient can view their current and past diagnosis and ICD-10 codes.

An admin can update the list of ICD-10 codes and associated diagnoses in the iTrust2 system [S2].

## 10.3 Sub-flows
 * [S1] The HCP enters an ICD-10 code from the dropdown list and after other information is entered, clicks submit.
 * [S2] The HCP doesn't enter an ICD-10 code from the dropdown list and after other information is entered, clicks submit.
 * [S2] An admin user enters an ICD-10 code and a name for the diagnosis and clicks add [E1].

## 10.4 Alternative Flows
 * [E1] The entered ICD-10 code does not follow the specified format. An error message is displayed.

## 10.5 Logging

| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1000              | Add a diagnosis | HCP | Patient | Create | Yes |
| 1001              | View a diagnosis | HCP | Patient | View | No|
| 1002              | View a diagnosis | Patient | HCP | View | Yes |
| 1003              | Update ICD-10 codes | Admin | none | Edit | No |

## 10.6 Data Format

**ICD-10-CM Diagnoses Code format:**  
| Attribute | Value Type or Value |
|-----------|---------------------|
| # of digits | 3–7 |
| Digit 1 | alpha |
| Digit 2 | numeric |
| Digits 3–7 | alpha (not case sensitive) or numeric |
| Decimal | after third digit |

Examples:  
* A78 – Q fever  
* A69.21 – Meningitis due to Lyme disease  
* S52.131a – Displaced fracture of neck of right radius, initial encounter for closed fracture  
Taken from [here.](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&ved=0ahUKEwjomZC0rvbWAhXJbSYKHYbaBIIQFggqMAE&url=https%3A%2F%2Fwww.cms.gov%2FMedicare%2FCoding%2FICD10%2Fdownloads%2FICD-10Overview.pdf&usg=AOvVaw2WX6e8poxe-N5EBfHZYUNi)

[List of ICD-10 codes.](http://www.icd10data.com/ICD10CM/Codes)

## 10.7 Acceptance scenarios

**Scenario 1 :: Updating the ICD-10 codes**  
Admin Tom Sank authenticates into iTrust2. He selects to update the list of ICD-10 codes. He adds code 'A27.0' which is Leptospirosis icterohemorrhagica but then removes it. He then adds 'T33' which is Superficial Frostbite. He is shown a success message that the changes were made.

**Scenario 2 :: Adding a diagnosis for a patient**  
HCP Shelly Vang authenticates into iTrust2. Dr. Vang chooses to document a new office visit for Brynn McClain (born May 1, 1997) on October 1, 2017 at Central Hospital with the note, "Brynn's fingers look blue. Not good". Dr. Vang enters Brynn's as 124.3lbs, height as 62.3in, blood pressure of 110/75 mmHg, household smoking status of "non-smoking household", a patient smoking status of "3 - Former smoker", HDL as 65, LDL as 102, and Triglycerides as 147. Dr. Vang selects the ICD-10 code of 'T33', which is Superficial Frostbite. The system displays a message that the office visit details were updated successfully.

**Scenario 3 :: Patient views diagnosis**  
Patient Jimmy John authenticates into iTrust2. He then selects to view that office visit on 11/11/2017 and is able to successfully see that he was diagnosed with Superficial Frostbite.
