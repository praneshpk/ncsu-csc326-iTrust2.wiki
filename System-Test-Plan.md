This is the page for our system tests.

Tucker - At least 3 tests for UC10 & UC12. <br/>
Pranesh - At least 3 tests for UC9 & UC11.
## [UC9 - Prescriptions](UC11-Prescriptions)
### TestID: addValidPrescription
**Preconditions**
>HCP Shelly Vang authenticates into iTrust2. Dr. Vang adds a new prescription with the name: `Percoxanphetamine`, dosage: `60`mg start date: `10/17/2017`, end date: `10/17/2018`, renewals: `0`, NDC code: `63481-062-001`

**Expected Results**
>The system displays a message that the prescription was successfully added

**Actual Results**
> ...

### TestID: updateValidPrescription
**Preconditions**
>HCP Shelly Vang authenticates into iTrust2. Dr. Vang selects a pre-existing prescription with the name: `Percoxanphetamine` and renews it.

**Expected Results**
>The system displays a message that the prescription was successfully renewed

**Actual Results**
> ...

### TestID: addInvalidPrescription
**Preconditions**
>HCP Shelly Vang authenticates into iTrust2. Dr. Vang adds a new prescription with the name: `Immortality`, dosage: `0`mg, start date: `7/7/7777`, end date: `6/6/6666`, renewals: `0`, NDC code: `42081-012-011`

**Expected Results**
>The system displays an error message for the incorrectly formatted fields

**Actual Results**
> ...

## UC10 - Diagnosis
(these are not my actual tests I am just outlining them.)

Precondition 1: Admin Tom Sank is a valid user in iTrust2 and is logged in. "Contusion of right ankle - S90.01" is the ICD-10 code that is in iTrust2.

Test 1a. Tom selects to edit the list of ICD-10 codes in the system and adds "Superficial frostbite - T33" and removes ICD-10 code "Contusion of right ankle - S90.01". Tom is shown a success message that the updates were successful in iTrust2.

Precondition 2: Bill Bay is a registered HCP in iTrust2 and is logged in. Sally Sue is a register patient in iTrust2 (with all of her info). "Superficial frostbite - T33" is the ICD-10 code that is in iTrust2. Bill selects on Sally to document an office visit for her. Does not edit demographic information and enters other general info about the office visit and her basic health metrics.

Test 2a. He selects "Superficial frostbite - T33" He then submits the office visit and is notified that he office visit was submitted successfully.

Test 2b.  He fails to select an ICD-10 code or a diagnosis. He then submits the office visit and is given an error message that an ICD-10 code was not entered.

Precondition 3: Precondition 2 and Test 2a.

Test 3a. Sally Sue logs in to iTrust2 and views her office visit and diagnosis.

## [UC11 - Password Functionality](UC11-PasswordFunctionality)
### TestID: userValidChangePassword
**Preconditions**
>Patient Jedward Dabonem authenticates into iTrust2. Jedward chooses to change his password by entering his current password: `mrspuffis1thiccbih` and entering his new password: `mrkrabsis1thiccbih`

**Expected Results**
>The system displays a success message: `Password has been changed successfully`

**Actual Results**
> ...

### TestID: resetPasswordLinkSent
**Preconditions**
>Patient Jedward Dabonem resets his password from the login screen by entering the email: `jedward.dabonem@tempinbox.com`

**Expected Results**
>The system displays a success message: `A reset link has been sent`

**Actual Results**
> ...

### TestID: userInvalidChangePassword
**Preconditions**
>Patient Jedward Dabonem authenticates into iTrust2. Jedward chooses to change his password by entering his current password: `mrspuffis1thiccbih` and entering his new password: `mrkrabsis1rlythiccbih`

**Expected Results**
>The system displays an error message: `Invalid new password`

**Actual Results**
> ...

## UC12 - Edit Demographics

Precondition 1: Bill Bay is a registered HCP in iTrust2 and is logged in. Sally Sue is a register patient in iTrust2 (with all of her info). Bill selects on Sally to document an office visit for her.

Test 1a. Bill changes her phone number to 111-111-1111. He then fills out the rest of the office visit and submits it. There is a success message displayed.

Test 1b. Bill changes her phone number to 123-2. He then fills out the rest of the office visit and submits it. There is an error message that says that the phone number was not entered correctly.

Test 1b. Bill erases her phone number and does not fill in anything in the input box. He then fills out the rest of the office visit and submits it. There is an error message that says that the phone number was not entered.