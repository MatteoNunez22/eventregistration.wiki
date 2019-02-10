# Requirement Model Document

Document Version Number: Version 1.0  
Date: February 7th, 2019

***

## 1. Functional Requirements

| id | Requirement |
| - | - |
| FR1 | The system shall be able to effortlessly provide an overview of collective and individual issues or concerns. |
| FR2  | The system shall be accessible from a personal computer through a web browser and from an Android smartphone through an application. |
| FR3  | The system should allow co-op administrators to securely sign-up and login. |
| FR4 | The system shall be able to keep track of data and show its evolution from previous semesters. |
| FR5  | The system shall send automated notifications to co-op administrators about new issues and concerns. |

## 2. Non Functional Requirements

| id | Requirement |
| - | - |
| NFR1 | The system should be able to handle all of the co-op administrators from all faculties logged in at the same time. |
| NFR2  | The system shall have an MTBF (mean-time between failures) exceeding 1500 hours. |
| NFR3  | The system shall have a backup database to prevent data loss or corruption. |
| NFR4 | The system shall securely encrypt the data stored in its database to prevent any breaches or leaks. |
| NFR5  | Low priority issues/bugs should be resolved in under 5 business days, medium priority within 3 days, and high priority within a day. |

## 3. User Stories

| id | Requirement |
| - | - |
| US1 | As a **co-op administrator**, I would like to be able to have access to all files of students and employers so that I can view and modify any errors or uncertainties. |
| US2  | As a **co-op administrator**, I would like to be able to view the status and statistics of co-op students per semester so that I can track the state and effectiveness of the program as a whole. |
| US3  | As a **co-op administrator**, I would like to be able to track the co-op progress of individual students so that I can detect any problems and resolve individual cases. |
| US4 | As a **co-op administrator**, I would like to be able to easily observe incomplete co-op placements and so that I can detect late or missing documents and submissions. |
| US5  | As a **co-op administrator**, I would like to send reminders to students so that I can prevent or notify about late submissions. |

## 4. Detailed specification of 5 most important use cases

| Use Case ID:           | US1                                                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Actors:                | Co-op Administrator, Co-op-perator System                                                                                   |
| Description:           | Co-op administrator is able to access all files of students and employers, view them and modify any errors or uncertainties |
| Data:                  | Co-op admin login credentials, searched user’s identity information (name, ID, or email, etc.)                              |
| Response:              | All files corresponding to the searched user                                                                                |
| Main success scenario: |  1. Co-op Admin logs in <br> 2. System verifies username & password <br>3. System shows admin its homepage <br>4. Admin selects student/employ directory <br>5. Admin searches for wanted student <br>6. System shows matched results <br>7. Admin accesses wanted user’s profile <br>8. Admin views or modifies selected document <br>9. Admin saves and closes document <br>10. Modified documents are saved to database                                                                                                                             |
| Alternative scenarios: |  3a.  No results matched keyword entered <br> - 3a.1  Admin enters user’s Id number <br>- 3a.2  Admin enters user’s phone number <br> - 3a.3  Admin enters user’s email address <br>6a.  Admin does not save modified document <br> - 6a.1  System prompts the admin to save file   |                                                                                                                        
| Exceptional scenarios  |  1a.  Co-op admin cannot log in to the system <br>3a.  Searched user does not exist in the system’s database <br>7a.  Searched user does not have any files in the system’s database <br>10a.  Co-op-perator system cannot communicate with database.  |