### General UI Checklist

1. Installation
- [ ] Check that the latest GoodKey build can be downloaded and installed without errors.
- [ ] Check that the application launches correctly after installation.
2. Authentication (Login & Signup)
- [ ] Check that login with a valid email is successful.
- [ ] Check that login with an existing passkey is successful.
- [ ] Check that a new passkey can be created successfully.
- [ ] Check that login with the newly created passkey works.
- [ ] Check that a passkey can be deleted successfully.
- [ ] Check that a new passkey can be created after deletion.
- [ ] Check that login with the newly created passkey works.
- [ ] Check that authorisation via GoodKey CLI commands is successful.
- [ ] Check that signup with a new email works successfully.
3. Create Organisation
- [ ] Check that login with organisation creation works when the user does not have an existing organisation.
- [ ] Check that creating a new organisation if the user already has one.
4. Keys Management
- [ ] Check that a new key can be created with different Key Label, Crypto periods,Providers and Types, Lengths/Curves, with different Modes (Mode, Signing, Encryption, Key Exchange),with different Algorithms and Hash functions.
- [ ] Check that a key can be imported via Drag & Drop of the key file.
- [ ] Check that a key can be imported via file upload.
- [ ] Check that sorting on the Keys page works correctly for all columns.
- [ ] Check that search on the Keys page works correctly with full and partial matches.
- [ ] Check that Key quotas are calculated correctly when creating a key.
- [ ] Check that Key quotas are linked to the Provider on which the key was created.
5. Key Details & Tabs
- [ ] Check that clicking the menu button (three dots) for a key opens the context menu.
- [ ] Check that all options in the context menu work correctly and navigate the user to the corresponding section.
- [ ] Check that clicking on a key opens the Key Details page.
- [ ] Check that the Details, Permissions, Operations, and Audit Log tabs are displayed correctly.
- [ ] Check that the deactivate button and its dropdown menu options (Downloads, Create CSR, Get Key Attestation, Delete Key) are visible and functional.
- [ ] Check that the Details tab displays the certificate linked to the key, creation date, and allows setting the quorum for signing operations.
- [ ] Check that the Permissions tab displays the Key Owner and Key Users, and allows adding a user to the key. - ?
- [ ] Check that users can be removed or have their roles changed to Approver, Auditor, or Operator.
- [ ] Check that the Operations tab displays all operations performed with the key.
- [ ] Check that sorting in the Operations tab works by Type, Creation Date, End Date, and Status.
- [ ] Check that the Audit Log tab displays all logs and allows sorting by Actions, Actors, and Date.
- [ ] Check that the Audit Log can be exported as JSON or CSV.
6. Key Activation & Deactivation
- [ ] Check that clicking the Deactivate button opens a confirmation pop-up.
- [ ] Check that clicking Deactivate in the pop-up successfully deactivates the key.
- [ ] Check that the Details tab shows the key status as Inactive after deactivation.
- [ ] Check that the Deactivate button changes to Activate after the key is deactivated.
- [ ] Check that clicking the Activate Key button opens a pop-up with Activate Key and Verification Required messages.
- [ ] Check that an email with a verification code is sent to the user when activation is requested.
- [ ] Check that the pop-up accepts the verification code and activates the key when the correct code is entered.
- [ ] Check that the verification code cannot be resent until 5 minutes after the last request.
- [ ] Check that the key status changes to Active after successful verification.
- [ ] Check that selecting Create CSR from the dropdown menu redirects the user to the CSR creation page.
7. Certificate Management
- [ ] Check that the Certificates page displays all created certificates.
- [ ] Check that sorting works correctly by Label, Type, ID, Issuer, Expires, and Key in both ascending and descending order for all columns.
- [ ] Check that search on the Certificates page works correctly with full and partial matches.
- [ ] Check that the Refresh button reloads the list of certificates and updates their status.
8. Certificate menu
- [ ] Check that clicking the menu button (three dots) opens the context menu.
- [ ] Check that selecting Details opens the certificate details view.
- [ ] Check that selecting Edit Label allows changing the certificate label.
- [ ] Check that selecting Download downloads the certificate file in the correct format.
- [ ] Check that selecting Delete successfully deletes the certificate and removes it from the list.
9. Create CSR
- [ ] Check that clicking the Add new button opens the menu with Create CSR and Install certificate options.
- [ ] Check that selecting Create CSR redirects the user to the CSR creation page.
- [ ] Check that selecting Install certificate redirects the user to the certificate Import page.
- [ ] Check that the Choose type for CSR from dropdown 
- [ ] Check that the Properties section allows selecting the key to be used for CSR creation.
- [ ] Check that after selecting a key, the Signing certificate field becomes available.
- [ ] Check that after selecting a signing certificate, the Signature algorithm field becomes available.
- [ ] Check that selecting a signature algorithm automatically populates the Hash algorithm field.
- [ ] Check that clicking the Create button successfully generates the CSR.
- [ ] Check that clicking the Reset button clears all fields.
- [ ] Check that the system prevents CSR creation if required fields are not filled.
- [ ] Check that validation errors are displayed for empty or invalid field values.
10.Install Certificate
- [ ] Check that selecting Install Certificate redirects the user to the certificate Import certificate page.
- [ ] Check that the Install Certificate page displays two options: Upload and Paste Base64.
11. Upload Option
- [ ] Check that the Upload option allows Drag & Drop of certificate files.
- [ ] Check that the Upload option allows selecting a file via file picker (Click to Upload).
- [ ] Check that supported certificate formats are accepted (PKCS#12,PKCS#7,PEM,DER).
- [ ] Check that an invalid or corrupted file displays an appropriate error message.
- [ ] Check that after successful certificate upload, the certificate name is displayed correctly.
- [ ] Check that the user can edit the certificate label clicking on button (Edit Label).
- [ ] Check that the user can delete the uploaded certificate and it is removed from the list.
- [ ] Check that after clicking the Import button, the certificates are displayed on the certificates page.
- [ ] Check that after clicking the Delete All button, the list of downloaded certificates is cleared.
12.Paste Base64 Option
- [ ] Check that the Paste Base64 option accepts valid PEM format.
- [ ] Check that clicking Add after pasting a valid PEM format successfully installs it.
- [ ] Check that pasting invalid or malformed PEM format shows an error message.
- [ ] Check that the installed certificate is displayed in the Certificates list with the correct metadata.
- [ ] Check that duplicate certificate uploads are handled correctly (error).
- [ ] Check that the system prevents adding empty Base64 input.
- [ ] Check that large certificate files are processed without errors.
- [ ] Check that after installing a certificate, the Refresh button updates the list instantly.
- [ ] Check that user can delete the newly installed certificate from the context menu.
- [ ] Check that you can add multiple certificates in PEM format.
- [ ] Check that after clicking the Delete All button, the list of downloaded certificates is cleared.
- [ ] Check that after clicking the Import button, the certificates are displayed on the certificates page.

13. Organisation

13.1 General Tab
- [ ] Check that clicking on the Organization Name allows editing.
- [ ] Check that after editing, the Save Changes and Reset buttons appear.
- [ ] Check that clicking Save Changes successfully updates the Organization Name.
- [ ] Check that clicking Reset discards changes and restores the previous value.
- [ ] Check that clicking Delete Organization deletes the organization and removes user access.

13.2 Members Tab
- [ ] Check that the Organization Owner is displayed correctly.
- [ ] Check that the search field allows searching for members by email or name.
- [ ] Check that the Invite Member button opens the invitation window.
- [ ] Check that the email input validates correct and incorrect email formats with notifications.
- [ ] Check that the role dropdown includes Admin, Security Officer, and Member.
- [ ] Check that clicking Invite sends an invitation to the entered email.
- [ ] Check that clicking Cancel closes the invitation window without sending.
- [ ] Check that after sending, the invited user appears in the member list with email, role, and Remove option.
- [ ] Check that clicking Remove deletes the member from the organization.

13.3 Teams Tab
- [ ] Check that the Teams tab displays a search field for teams.
- [ ] Check that the Create Team button opens the team creation window.
- [ ] Check that the Team Name field accepts valid input.
- [ ] Check that the Add Users dropdown lists only members who accepted the organization invite.
- [ ] Check that multiple users can be selected and added to the team.
- [ ] Check that clicking Create successfully creates the team and displays it on the Teams tab.
- [ ] Check that clicking Cancel closes the window without creating a team.
- [ ] Check that the Delete Team button successfully deletes the selected team.

13.4 Integration Tab (Slack)
- [ ] Check that the Integration tab displays Slack integration status.
- [ ] Check that clicking Activate redirects the user to the Slack authorization page.
- [ ] Check that the user can select a Slack workspace and approve integration.
- [ ] Check that after approval, a Success message is displayed with “Your Slack Integration Has Been Installed” and a Homepage button.
- [ ] Check that clicking Homepage redirects back to the Integration tab.
- [ ] Check that after integration, a “Connection to Workspace to Get Started” message and Connect button are shown.
- [ ] Check that clicking Connect redirects the user to Slack authorization again.
- [ ] Check that after successful connection, a confirmation message appears: “Your Slack Connection Has Been Installed”.
- [ ] Check that a Slack notification is received: You Have Successfully Installed a GoodKey Slack Application.
- [ ] Check that the application can send operation notifications.
- [ ] Check notification is sent when a token is about to expire (7 and 1 day).
- [ ] Check notification is sent when a token is expired.
- [ ] Check “Manage access tokens” action is available.
- [ ] Check notification is sent when a key is about to expire (7 and 1 day).
- [ ] Check notification is sent when a key is expired.
- [ ] Check “Manage keys” action is available.
- [ ] Check notification is sent when an operation is pending approval.
- [ ] Check quorum size and approved/rejected counters are displayed.
- [ ] Check notification is sent when an operation is completed.
- [ ] Check notification is sent when approval is required.
- [ ] Check Approve/Reject buttons are available and functional.
- [ ] Check counters update correctly after user actions.
- [ ] Check operation status changes to Completed after quorum is reached.
- [ ] Check Slack formatting (icons, colors, buttons) is correct.
- [ ] Check users without permissions don’t receive approval requests.

13.5 Access Token Tab
- [ ] Check that search works correctly.
- [ ] Check Delete All button removes all tokens on the page.
- [ ] Check Create Token button opens the token creation page.
- [ ] Check columns Name, Preview, Created Date, Status, Expires are displayed and sorting works for each column.
Token menu
- [ ] Check three-dot menu is available for each token.
- [ ] Check Details opens Access Token Details page.
- [ ] Check Scopes displays assigned permissions.
- [ ] Check Permissions shows Allowed Keys, Allowed Certificate, Restricted IP Address.
- [ ] Check Audit Log displays Action, Date and option to download JSON file.
- [ ] Check Regenerate opens regeneration form.
- [ ] Check Delete opens confirmation pop-up and user can delete token
Permissions tab
- [ ] Check that keys linked to the token are displayed correctly.
- [ ] Check that clicking the close icon near a key removes it from the token.
- [ ] Check that clicking on the dropdown allows browsing and adding available keys.
- [ ] Check that certificates automatically linked to the selected key are displayed.
- [ ] Check that clicking Remove Automatically Added Resources removes certificates linked to keys, but keeps manually added resources.
- [ ] Check that after any change, Save and Reset buttons appear.
- [ ] Check that clicking Save applies and stores changes.
- [ ] Check that clicking Reset discards changes and restores the previous state.
Scopes tab
- [ ] Check that selecting new scopes (e.g., adding User Permissions Key) updates token configuration.
- [ ] Check that clicking Save persists the selected scopes.
- [ ] Check that clicking Reset discards changes and restores previous scopes.
- [ ] Check that changes in Permissions and Scopes are logged in the Audit Log (with Action, Date, Actor).
Create Token
- [ ] Check validation prevents creating token with duplicate name.
- [ ] Check Expiration allows setting valid days.
- [ ] Check Allowed Case allows adding keys.
- [ ] Check Allowed Certificate allows adding certificates.
- [ ] Check Restricted IP Address is displayed by default.
- [ ] Check Scopes section (Organization, Key, User checkboxes).
- [ ] Check Cancel button cancels creation.
- [ ] Check Create Token button creates a token and message Access Token Has Been Created is shown.
- [ ] Check unique token value is displayed.
- [ ] Check Copy button copies token.
- [ ] Check Back button navigates back to Access Token tab.
Regenerate Token
- [ ] Check token name and expiration fields are displayed.
- [ ] Check ability to set expiration by days or specific date.
- [ ] Check Regenerate Token creates new token and message Access Token has been regenerated is shown.
- [ ] Check Copy button copies regenerated token.
- [ ] Check Back button navigates back to Access Token tab.
Delete Token
- [ ] Check delete confirmation pop-up appears.
- [ ] Check warning message “Any resource using this token will no longer be able to access GoodKey API” is displayed.
- [ ] Check Cancel button closes pop-up.
- [ ] Check Delete Token removes token.
- [ ] Check deleted token is no longer displayed in the list.
- [ ] Check that using a token created by another user fails.
- [ ] Check that creating a token with limited keys/certificates allows access only to those resources. Expected result: only selected keys/certificates are accessible.
- [ ] Check that logging in with a valid token in CLI or desktop client is successful. Expected result: login succeeds, allowed operations can be performed.
- [ ] Check that using a token for an action outside allowed scopes is blocked. Expected result: operation fails, and a message is displayed

### Role Permissions Checklist
Admin
- [ ] Check that Admin can create and delete teams.
Expected result: Teams are successfully created or deleted.
- [ ] Check that Admin can rename the organization.
Expected result: Organization name updates successfully.
- [ ] Check that Admin has access to Slack integration.
Expected result: Slack connection and notifications are available.
- [ ] Check that Admin can create, edit, and delete keys.
Expected result: All key operations complete successfully.
- [ ] Check that Admin can create, regenerate, and delete access tokens.
Expected result: Token operations are available and work correctly.
- [ ] Check that Admin can create and import certificates.
Expected result: Certificate creation/import completes successfully.
- [ ] Check that Admin can view organization audit log.
Expected result: Audit log tab and all related entries are visible.
- [ ] Check that Admin can manage permissions and roles of other members.
Expected result: Role changes are applied correctly.

Security Officer
- [ ] Check that Security Officer can create an organization.
Expected result: Organization is created successfully.
- [ ] Check that Security Officer can create CSR.
Expected result: CSR is created successfully and displayed in the list.
- [ ] Check that Security Officer can create and regenerate tokens.
Expected result: Token creation and regeneration work correctly.
- [ ] Check that Security Officer can create keys.
Expected result: Keys are successfully created and available for use.
- [ ] Check that Security Officer can create and import certificates.
Expected result: Certificate creation/import completes successfully.
- [ ] Check that Security Officer cannot manage teams.
Expected result: Team management options (create, delete, rename) are not visible or disabled.
- [ ] Check that Security Officer can see the Audit Log tab but cannot view its content.
Expected result: The “Audit Log” tab is visible but empty or restricted.

Member
- [ ] Check that Member can create an organization.
Expected result: Organization creation succeeds.
- [ ] Check that Member can create CSR, keys, and tokens (including regeneration).
Expected result: All allowed operations work successfully.
- [ ] Check that Member can view all information related to a key (including logs).
Expected result: Key details, activity logs, and metadata are visible.
- [ ] Check that Member cannot open tokens.
Expected result: Access to token details is restricted or shows an error message.
- [ ] Check that Member cannot create or import certificates.
Expected result: Buttons or actions for certificate creation/import are not available.
- [ ] Check that Member cannot connect Slack.
Expected result: Slack integration tab is hidden or shows “Access denied.”
- [ ] Check that Member does not have the Audit Log tab.
Expected result: Audit Log tab is not visible in the UI.
- [ ] Check that Member cannot manage teams.
Expected result: Team management buttons (create, edit, delete) are not available.

### Key-Specific Roles Checklist

Owner
- [ ] Check that the Owner can modify key settings (name, expiration, permissions).
Expected result: Key settings update successfully.
- [ ] Check that the Owner can assign Approver, Auditor, or Operator roles.
Expected result: Role assignments are saved and displayed correctly.
- [ ] Check that if the key is owned by the organization, both Admin and Security Officer can act as Owners.
Expected result: Both can modify key permissions and settings.

Approver
- [ ] Check that the Approver can approve or reject cryptographic operations.
Expected result: Approvals update operation status correctly (e.g., “Approved,” “Rejected”).
- [ ] Check that the Approver cannot modify key settings.
Expected result: “Edit Key” options are unavailable.

Auditor
- [ ] Check that the Auditor can view operation logs for the key.
Expected result: Audit entries are visible but not editable.
- [ ] Check that the Auditor cannot perform or approve any cryptographic operations.
Expected result: “Sign,” “Encrypt,” or “Approve” buttons are disabled.

Operator
- [ ] Check that the Operator can perform cryptographic operations (signing, encrypting).
Expected result: Operation completes successfully.
- [ ] Check that the Operator cannot approve operations.
Expected result: Approval buttons are hidden.
- [ ] Check that the Operator cannot modify key settings or permissions.
Expected result: Key configuration fields are read-only.

### Testing resources: 

https://peculiarventures.github.io/goodkey-demo-ca/ - to create a certificate

https://peculiarventures.github.io/goodkey-demo-ui-web/login - to create operation

https://key-generate.vercel.app/ - to create key

