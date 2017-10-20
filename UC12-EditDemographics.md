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

## 1.7 Acceptance Scenarios
Tim's information:
* First Name - "Tim"
* Last Name - "Tum"
* Preferred Name - "Tum Tim"
* Mother (username) - n/a
* Father (username) - n/a
* Email - "timtamtum@gmanizzle.com"
* Street Address 1 - 321 Street Road
* Street Address 2 - n/a
* City - "County"
* State - "KY"
* Zip Code - "40233"
* Phone - 111-111-1111
* Date of Birth - 12/12/2012
* Ethnicity - "Pacific Islander"
* Gender - Male

**Scenario 1 :: HCP changes patient's email** 
HCP Shelly Vang authenticates into iTrust2. She selects to document an office visit for Tim Tum on 11/11/2017. She changes his email to "tomtemtam@gmanizzle.com" and fills out and submits the rest of the office visit. Dr. Vang is shown a success message.

**Scenario 2 :: HCP changes patient's city** 
HCP Shelly Vang authenticates into iTrust2. She selects to document an office visit for Tim Tum on 11/11/2017. She changes his city to "Tatlatent" and fills out and submits the rest of the office visit. Dr. Vang is shown a success message. 

**Scenario 3 :: HCP changes patient's preferred name**  
HCP Shelly Vang authenticates into iTrust2. She selects to document an office visit for Tim Tum on 11/11/2017. She changes his preferred name to "Tom Tem" and fills out and submits the rest of the office visit. Dr. Vang is shown a success message.