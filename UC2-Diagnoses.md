## 2.1 Preconditions
The iTrust2 User has authenticated themselves in the iTrust2 Medical Records system.

## 2.2 Main Flow
An HCP begins documenting an office visit for a patient. The HCP can enter the basic information, basic health information, and the diagnosis and ICD-10 codes [S1].

A patient can view their current and past diagnosis and ICD-10 codes.

An admin can edit the list of ICD-10 codes in the iTrust2 system.

## 2.3 Sub-flows
 * [S1] The HCP enters a diagnosis and an ICD-10 code and then clicks submit.
 * [S2] A patient selects one of their past office visits and view their diagnosis.
 * [S3] An admin updates the list of ICD-10 codes in the system.

## 2.4 Alternative Flows
 * [A1] The HCP enters an ICD-10 code that does not exist in the system. An error message is displayed.
 * [A2] The HCP doesn't enter an ICD-10 for the office visit. An error message is displayed.
 * [A3] The admin tries to delete all of the ICD-10 codes in the system. An error message is displayed.

## 2.5 Logging

## 2.6 Data Format