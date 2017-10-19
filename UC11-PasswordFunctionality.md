## 11.1 Preconditions
A user is registered in the iTrust2 Medical Records system. The HCP has authenticated themselves in the iTrust2 Medical Records system.

## 11.2 Main Flow
A user selects to change their password from the navigation bar at the top of the page. The user enters the required information [S1].

A user selects to reset their password from the login screen. The user is sent a confirmation email which then directs them to reset their password [S2].

## 11.3 Sub-flows
 * [S1] The user enters their current password in the current password field, their new password in the new password field, and their new password again in the new password confirmation field. The user clicks submit [E1][E2].
 * [S2] The user navigates to their inbox and selects the provided link [E3]. The user enters their new password in the new password field, and their new password again in the new password confirmation field. The user clicks submit [E1][E2].

## 11.4 Alternative Flows
 * [E1] The current password is incorrect. Display an error message.
 * [E2] The new password does not match the new password confirmation. Display an error message.
 * [E3] The patient does have an email account associated with it. Display an error message.

## 11.5 Logging
| Transaction Code | Verbose Description | Logged in MID | Secondary MID | Transaction Type | Patient Viewable |
|------------------|---------------------|---------------|---------------|------------------|------------------|
| 1100             | Changed Password | User| N/A | Edit | Yes |
| 1110             | Reset Password | User | N/A | Edit | Yes |

## 11.6 Data Format
| Field | Format |
|------------------|---------------------|
| New password         | 6-20 characters |

## 11.7 Acceptance Scenarios
**Scenario 1: Patient changes their password**

Patient Jedward Dabonem authenticates into iTrust2. Jedward chooses to change his password by entering his current password `squidwardrules123`, his new password to `squilliamsunibrow` and again for confirmation. The system displays a message that the password has been changed successfully.

**Scenario 2: Patient resets their password**

Patient Jedward Dabonem selects the reset password link from the iTrust2 login screen. Jedward enters his email `jedward.dabonem@tempinbox.com` into the text field and hits submit. The system displays a message: `A reset link has been sent`. Jedward navigates to his inbox and opens the reset password email from iTrust2 and clicks the link. iTrust prompts for a new password, and Jedward enters in `squiddydaddy`, again for confirmation and hits submit. The system displays a message that the password has been successfully reset.

**Scenario 3: HCP changes their password**

HCP Shelly Vang authenticates into iTrust2. Dr. Vang chooses to change her password by entering her current password `bigpharmarules`, her new password to `smallpharmarules2` and again for confirmation. The system displays a message that the password has been changed successfully.
