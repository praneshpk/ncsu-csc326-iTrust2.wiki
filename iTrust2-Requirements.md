### Overview:
This page explains each of the [requirements](https://pages.github.ncsu.edu/engr-csc326-staff/326-course-materials/team-project/problem-stmt) being asked to add to the iTrust2 healthcare system. The updates will be taking place beginning on October 11, 2017 and will be complete to deliver to customers on November 21, 2017.

Below includes multiple sections:
 - Glossary defining common terms used in the project wiki.
 - Functional requirements includes a link to each of the enhancement's details.
 - Use case diagram describes how the updated functionality will be able to be used and by who.
 - Non-functional requirements explain the important business aspects of the updates.
 - Constraints explain how the updates will be made at a very high level.

### Glossary:
  * Use-case: A single functionality that is included as part of the software. This use-case can be performed in multiple ways, however it should be one common functionality.
  * Functional Requirement: Requirements that specify a function that a  system or system component must be able to perform
  * Non-functional Requirement: Not specifically concerned with the functionality of a system but place restrictions on the product being developed.
  * Constraint: Not user‐visible; imposed by the client that restricts the implementation of the system or the development process.
  * ICD-10 Code: Used by physicians and other healthcare providers to classify and code all diagnoses, symptoms and procedures recorded in conjunction with hospital care in the United States.

### Functional Requirement Links:
  * [UC9 Prescriptions](UC9-Prescriptions)
  * [UC10 Diagnoses](UC10-Diagnoses)
  * [UC11 Password Functionality](UC11-PasswordFunctionality)
  * [UC12 Edit Demographics (HCP)](UC12-EditDemographics)

### Use Case Diagram:
![use case diagram - page 1 1](https://media.github.ncsu.edu/user/4611/files/959234b8-b4d9-11e7-8784-f8ae8c54ba94)

### Use Case Description:
The HCP begins executing the scenario in the document office visit use case, then has the option of executing any combination of add prescription, update patient demographics, and add diagnoses use cases.

The patient begins executing the view office visit scenario and has the option to execute the view diagnoses scenario in the diagnoses use case. The patient can also execute the scenario to view prescriptions.

Any user can execute the change password use case.

### Non-Functional Requirements:
  * **Reliability** - The software needs to be available at all times because of the importance of healthcare systems.
  * **Security** - The data stored within the databases should only be able to be accessed by the healthcare workers who need it.
  * **Usability** - The user interfaces should be simple to use to allow workers to focus more on the patients than trying to work the software.

### Constraints:
  * The software will be implemented with a Java backend which will interact with the frontend using the Spring MVC platform.
  * Tests will be written using Selenium and Cucumber.
  * The updated functionality given in the requirements will need to be completed by November 21st.

