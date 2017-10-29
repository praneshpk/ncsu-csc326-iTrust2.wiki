Our Cucumber feature tests have been divided into three different parts depending on the role of the user: admin, HCP, or user.

**********************************Admin User Tests:**********************************
<pre>#Author: Kat Mitchell (ksmitch3)

Feature: Admin Black Box
    As an admin user
    I want to be able to add new prescriptions and diagnoses to the system
    So that HCP's can log these for their patients
    
Scenario Outline: Valid Prescription creation
    Given a prescription with the NCD code <ndcCode> and name <name> does NOT already exist
    When an admin attempts to create a new prescription with the NDC code <ndcCode> and name <name>
    Then the prescription is successfully created with the given information
    
Examples:
    | ndcCode     | name                     |
    |63323-459-09 | Heparin Sodium Injection |
    |0409-6509-01 | Vancomycin               |
    |0003-0857-22 | Happiness                |
    
Scenario Outline: Valid Diagnosis creation
    Given the diagnosis with the ICD-10 code <icdCode> and name <name> does NOT already exist
    When an admin attempts to create a new diagnosis with the ICD-10 code <icdCode> and name <name>
    Then the diagnosis is successfully created with the given information
    
Examples:
    | icdCode     | name                                   |
    | T68         | Hypothermia                            |
    | W56         | Contact with nonvenomous marine animal |
    | W53         | Contact with rodent                    |

Scenario Outline: Duplicate Prescription creation
    Given a prescription with the NCD code <ndcCode> and name <name> already exists
    When an admin attempts to create a new prescription with the NDC code <ndcCode> and name <name>
    Then the prescription is not successfully created
    
Examples:
    | ndcCode     | name                     |
    |63323-459-09 | Heparin Sodium Injection |
    |0409-6509-01 | Vancomycin               |
    |0003-0857-22 | Happiness                |
    
Scenario Outline: Duplicate Diagnosis creation
    Given the diagnosis with the ICD-10 code <icdCode> and name <name> already exists
    When an admin attempts to create a new diagnosis with the ICD-10 code <icdCode> and name <name>
    Then the diagnosis is not successfully created
    
Examples:
    | icdCode     | name                                   |
    | T68         | Hypothermia                            |
    | W56         | Contact with nonvenomous marine animal |
    | W53         | Contact with rodent                    |
    
Scenario Outline: Invalid Prescription creation
    When an admin attempts to create a new prescription with the NDC code <ndcCode> and name <name>
    Then the prescription is not successfully created
    
Examples:
    | ndcCode     | name                     |
    |200553234556 | Heparin Sodium Injection |
    |3            | Vancomycin               |
    |03-0857-22   | Happiness                |
    
Scenario Outline: Invalid Diagnosis creation
    When an admin attempts to create a new diagnosis with the ICD-10 code <icdCode> and name <name>
    Then the diagnosis is not successfully created

Examples: 
    | icdCode     | name                                   |
    | T           | Hypothermia                            |
    | 56W         | Contact with nonvenomous marine animal |
    | hello       | Contact with rodent                    |
    

Scenario Outline: Valid edit of existing Prescription
    Given a prescription with the NCD code <ndcCode> and name <name> already exists
    When an admin attempts to edit the prescription's fields to the NDC code <newNDCCode> and name <newName>
    Then the prescription is successfully edited

Examples:
    | ndcCode     | name                     | newNDCCode      | newName         |
    |63323-459-09 | Heparin Sodium Injection | 0405-6589-33    | Sunscreen       |
    |0409-6509-01 | Vancomycin               | 5696-3549-01    | Bleach          |
    |0003-0857-22 | Happiness                | 4409-6549-21    | Dose of Reality |
    
Scenario Outline: Valid edit of existing Diagnosis
    Given the diagnosis with the ICD-10 code <icdCode> and name <name> already exists
    When an admin attempts to edit the diagnosis fields to the ICD-10 code <newICDCode> and name <newName>
    Then the diagnosis is successfully edited
 
Examples: 
    | icdCode | name                                   | newICDCode | newName                              |
    | T68     | Hypothermia                            | T69        | Other effects of reduced temperature |
    | W56     | Contact with nonvenomous marine animal | W58        | Contact with crocodile or alligator  |
    | W53     | Contact with rodent                    | W55        | Contact with other mammals           |
    
Scenario Outline: Invalid edit of existing Diagnosis
    Given the diagnosis with the ICD-10 code <icdCode> and name <name> already exists
    When an admin attempts to edit the diagnosis fields to the ICD-10 code <newICDCode> and name <newName>
    Then the diagnosis is not successfully edited
 
Examples: 
    | icdCode | name                                   | newICDCode | newName                              |
    | T68     | Hypothermia                            | 222        | This is the reason I'm not a HCP     |
    | W56     | Contact with nonvenomous marine animal | cat        | Crazy cat lady disease               |
    | W53     | Contact with rodent                    | 0D3        | Contact with past demons             |</pre>

**********************************HCP User Tests:**********************************
<pre>#Author: Kat Mitchell (ksmitch3)

Feature: HCP Black Box
    As an HCP
    I want to be able to associate existing Diagnoses and Prescriptions with an Office Visit
    So that patients can view this information
    
Scenario Outline: Add prescription to office visit
    Given a patient exists in the system
    And there's a Prescription with NDC code <ndcCode> and name <name>
    When an HCP begins logging an office visit for a patient
    And this prescription is selected and assigned a dosage <dosage>, start date <start>, end date <end>, and number of renewals <renewals>
    Then the prescription is sucessfully perscribed to the patient
    
Examples:
    | ndcCode     | name                     | dosage | start      | end       | renewals |
    |63323-459-09 | Heparin Sodium Injection | 34.1   | 12/24/2017 | 3/05/2018 | 0        | 
    |0409-6509-01 | Vancomycin               | 15.0   | 05/22/2018 | 8/09/2018 | 1        |
    |0003-0857-22 | Happiness                | 5.6    | 11/16/2017 | 11/16/2018| 12       |

Scenario Outline: Add diagnosis to office visit
    Given a patient exists in the system
    And there's a Diagnosis with ICD-10 code <icdCode> and name <name>
    When an HCP begins logging an office visit for a patient
    And this diagnosis is selected
    Then the diagnosis is sucessfully given to the patient
    
Examples:
    | icdCode     | name                                   |
    | T68         | Hypothermia                            |
    | W56         | Contact with nonvenomous marine animal |
    | W53         | Contact with rodent                    |
    
Scenario Outline: Edit patient demographics
    Given a patient exists in the system
    When an HCP begins logging an office visit for a patient
    And the HCP selects to edit their demographics to <firstName>, <lastName>, <email>, <address1>, <city>, <zip> and <phone>
    Then the patient's demographics are successfully updated
    
Examples:
    | firstName      | lastName      | email                   | address1         | city       | zip   | phone      |
    | Richard        | Smith         | richsmith@gmail.com     | 4555 Normie Road | Gray Town  | 27545 | 1234569123 |
    | Banana         | Man           | fruitsmoothie@gmail.com | 4555 Tropics Ln  | Apple Town | 27738 | 9192222222 |
    | Who's Really   | Reading this? | hawkeyes@gmail.com      | 4555 Observer Rd | Nosy City  | 34502 | 1800988230 |</pre>

**********************************User Tests**********************************
<pre>#Author: Kat Mitchell (ksmitch3)

Feature: User Black Box
    As an non personal user
    I want to view my prescriptions and diagnoses
    So that I can improve my health
    
Scenario Outline: View past prescriptions
    Given a patient exists and has logged in
    And an HCP has prescribed them the drug with NDC code <ndc> and name <name>
    When they navigte to the View Prescriptions page
    Then the correct prescription is displayed
    
Examples:
    | ndcCode     | name                     |
    |63323-459-09 | Heparin Sodium Injection |
    |0409-6509-01 | Vancomycin               |
    |0003-0857-22 | Happiness                |
    
Scenario Outline: View past diagnoses
    Given a patient exists and has logged in
    And an HCP has diagnosed them with an illness with ICD-10 code <icd> and <name>
    When they navigte to the View Diagnoses page
    Then the correct diagnosis is displayed
    
Examples:
    | icdCode     | name                                   |
    | T68         | Hypothermia                            |
    | W56         | Contact with nonvenomous marine animal |
    | W53         | Contact with rodent                    |</pre>