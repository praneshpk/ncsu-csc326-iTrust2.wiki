# Design Document
## UC9
Our design for adding prescriptions is pretty cut and dry from the REST API design paradigm. There will be a page for adding prescriptions to the system in the HCP's view, and from there a prescription can be created, associated with a patient, and then optionally associated with an office visit. This page will call an endpoint in APIPrescriptionController which will create the Prescription object, add it to a list of the prescriptions for the selected patient, and added to an office visit if one was specified. In the backend, Prescription is a persistent class that will have a table in the database. Each Patient object will have a list of Prescription objects that are associated with it. Each OfficeVisit will have a Prescription field that can be null if no prescription is added. There also be a page only accessible to admin users that allows NDC codes to be added or deleted. This will be facilitated by a table in the DB storing the added NDC codes, and two endpoints in the prescription controller that allows NDC codes to be added or deleted from the system.
![Prescription UML Diagram](https://media.github.ncsu.edu/user/4611/files/cdd6669c-b285-11e7-90f2-b96aeea32aa0)
## UC10
The admin user will be able to add/delete new ICDCodes which will each correspond to exactly one Diagnosis. The ICD-10 information is in a structured format that contains the diagnosis name and associated ICD-10 code. Each Diagnosis is associated with both a patient and an office visit. Patients can view current and past Diagnoses associated with themselves, but can only receive one diagnosis per office visit.
![diagnosis - page 1](https://media.github.ncsu.edu/user/4621/files/53755660-b3ed-11e7-82f8-21a1278dffec)
## UC11
![PW UML Diagram](https://media.github.ncsu.edu/user/4611/files/8097f9bc-b34e-11e7-93ab-a4879b1e09eb)
## UC12
HCP users can modify a patient's demographics when logging an office visit for them. The demographics they give the patient will determine what health metrics they can log for them
![edit patient demographcs - page 1](https://media.github.ncsu.edu/user/4621/files/467fd3f4-b3ed-11e7-9b82-8db1745bbc03)