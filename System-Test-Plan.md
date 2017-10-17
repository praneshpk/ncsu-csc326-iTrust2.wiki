This is the page for our system tests.

Tucker - At least 3 tests for UC10 & UC12. <br/>
Pranesh - At least 3 tests for UC9 & UC11.

## UC10 - Diagnosis
(these are not my actual tests I am just outlining them.)

Precondition 1: Admin Tom Sank is a valid user in iTrust2 and is logged in. "Contusion of right ankle" and "S90.01" is the ICD-10 code that is in iTrust2.

Test 1a. Tom selects to edit the list of ICD-10 codes in the system and adds "Superficial frostbite" and its corresponding ICD-10 code of "T33" and removes ICD-10 code "S90.01". Tom is shown a success message that the updates were successful in iTrust2.

Precondition 2: Precondition 1 and Test 1a. Bill Bay is a registered HCP in iTrust2 and is logged in. Sally Sue is a register patient in iTrust2 (with all of her info). Bill selects on Sally to document an office visit for her. Does not edit demographic information and enters other general info about the office visit and her basic health metrics.

Test 2a. He then enters "Superficial frostbite" as the diagnosis and enters ICD-10 code "T33" He then submits the office visit and is notified that he office visit was submitted successfully.

Test 2b. He then enters "Contusion of right ankle" as the diagnosis and enters ICD-10 code "S90.01" He then submits the office visit and is given an error message that the ICD-10 code that he entered is not currently in the iTrust2 system.

Test 2c.  He fails to enter an ICD-10 code or a diagnosis. He then submits the office visit and is given an error message that an ICD-10 code was not entered.

Precondition 3: Precondition 2 and Test 2a.

Test 3a. Sally Sue logs in to iTrust2 and views her office visit and diagnosis.

## UC12 - Edit Demographics

Precondition 1: Bill Bay is a registered HCP in iTrust2 and is logged in. Sally Sue is a register patient in iTrust2 (with all of her info). Bill selects on Sally to document an office visit for her.

Test 1a. Bill changes her phone number to 111-111-1111. He then fills out the rest of the office visit and submits it. There is a success message displayed.

Test 1b. Bill changes her phone number to 123-2. He then fills out the rest of the office visit and submits it. There is an error message that says that the phone number was not entered correctly.

Test 1b. Bill erases her phone number and does not fill in anything in the input box. He then fills out the rest of the office visit and submits it. There is an error message that says that the phone number was not entered.