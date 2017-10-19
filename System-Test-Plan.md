## [UC9 - Prescriptions](UC9-Prescriptions)
**Preconditions for all tests**
>HCP Shelly Vang exists and authenticates into iTrust2. Patient Jedward Dabonem exists in iTrust2.

### TestID: addValidPrescription
**Description**
>Dr. Vang selects to a new prescription with the following information
* office visit: `Jedward Dabonem` on `10/17/2017`
* name: `Percocet`
* dosage: `60`mg
* start date: `10/17/2017`
* end date: `10/17/2018`
* renewals: `0`

**Expected Results**
>The system displays a message that the prescription was successfully added.

**Actual Results**
> ...

### TestID: updateValidPrescription
**Description**
>Dr. Vang selects to choose a pre-existing prescription with the name: `Percocet` for `Jedward Dabonem` and renews it.

**Expected Results**
>The system displays a message that the prescription was successfully renewed

**Actual Results**
> ...

### TestID: addInvalidPrescription
**Description**
>Dr. Vang selects to add a new prescription with the following information
* office visit: `Jedward Dabonem` on `10/17/2017`
* name: `Immortality`
* dosage: `0`mg
* start date: `7/7/7777`
* end date: `6/6/6666`
* renewals: `0`

**Expected Results**
>The system displays an error message for the incorrectly formatted fields and nonexistent name in database

**Actual Results**
> ...

## [UC10 - Diagnoses](UC10-Diagnoses)
### TestID: updateICD10Codes
**Preconditions**
>Admin Tom Sank is a valid admin in iTrust2 and is logged in. `Contusion of right ankle - S90.01` is the ICD-10 code that is in iTrust2.

**Description**
>Tom selects to edit the list of ICD-10 codes in the system and adds `Superficial frostbite - T33` and removes ICD-10 code `Contusion of right ankle - S90.01`.

**Expected Output**
>Tom is shown a success message that the updates were successful in iTrust2.

**Actual Output**
>...

### TestID: correctlySelectICD10Code

**Precondition**
>HCP Shelly Vang is a registered HCP in iTrust2 and is logged in. Jedward Dabonem is a register patient in iTrust2. `Superficial frostbite - T33` is the ICD-10 code that is in iTrust2. Dr. Vang selects Jedward to document an office visit for her. Does not edit demographic information and enters other general info about the office visit and her basic health metrics.

**Description**
>He selects `Superficial frostbite - T33` and submits the office visit.

**Expected Output**
>He is notified that he office visit was submitted successfully.

**Actual Output**
>...

### TestID: failsToSelectICD10Code

**Precondition**
>HCP Shelly Vang is a registered HCP in iTrust2 and is logged in. Jedward Dabonem is a register patient in iTrust2. `Superficial frostbite - T33` is the ICD-10 code that is in iTrust2. Dr. Vang selects Jedward to document an office visit for her. Does not edit demographic information and enters other general info about the office visit and her basic health metrics.

**Description**
>He fails to select an ICD-10 code or a diagnosis and submits the office visit.

**Expected Output**
>He is given an error message that an ICD-10 code was not entered.

**Actual Output**
>...

### TestID: patientViewsDiagnosis

**Precondition**
>The test correctlySelectICD10Code

**Description**
>Jedward Dabonem logs in to iTrust2, clicks to view office visit, selects the date his office visit was on, and views his diagnosis.

**Expected Output**
>Jedward Dabonem is able to view his diagnosis.

**Actual Output**
>...

## [UC11 - Password Functionality](UC11-PasswordFunctionality)
**Preconditions for all tests**
>Patient Jedward Dabonem is a registered user of iTrust2.

### TestID: userValidChangePassword
**Preconditions**
>Patient Jedward Dabonem authenticates into iTrust2.

**Description**
>Jedward selects to change his password by entering his current password: `mrspuffis1thiccbih` and entering his new password: `mrkrabsis1thiccbih`

**Expected Results**
>The system displays a success message: `Password has been changed successfully`

**Actual Results**
> ...

### TestID: userInvalidChangePassword
**Preconditions**
>Patient Jedward Dabonem authenticates into iTrust2.

**Description**
>Jedward selects to change his password by entering his current password: `mrspuffis1thiccbih` and entering his new password: `mrkrabsis1rlythiccbih`

**Expected Results**
>The system displays an error message: `Invalid new password`

**Actual Results**
> ...

### TestID: resetPasswordLinkSent
**Description**
>Patient Jedward Dabonem selects to reset his password from the login screen by entering the email: `jedward.dabonem@tempinbox.com`

**Expected Results**
>The system displays a success message: `A reset link has been sent`

**Actual Results**
> ...

## [UC12 - Edit Demographics](UC12-EditDemographics)

**Preconditions for all tests in this use case**
>HCP Shelly Vang is a registered HCP in iTrust2 and is logged in. Jedward Dabonem is a register patient in iTrust2. Dr. Vang selects Jedward to document an office visit for him.

### TestID: correctlyChangesPatientPhoneNumber

**Description**
>Dr. Vang changes her phone number to 111-111-1111. She then fills out the rest of the office visit and submits it.

**Expected Output**
> There is a success message displayed.

**Actual Output**
>...

### TestID: incorrectlyChangesPatientPhoneNumber

**Description**
>Dr. Vang changes her phone number to 123-2. She then fills out the rest of the office visit and submits it.

**Expected Output**
> There is an error message that says that the phone number was not entered correctly.

**Actual Output**
>...

### TestID: deletesPatientPhoneNumber

**Description**
>Dr. Vang erases her phone number. Her then fills out the rest of the office visit and submits it.

**Expected Output**
>There is an error message that says that the phone number was not entered.

**Actual Output**
>...