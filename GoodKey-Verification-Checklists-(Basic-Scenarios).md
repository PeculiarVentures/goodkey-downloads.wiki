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
- [ ] Check that creating a new organisation is rejected if the user already has one.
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
- [ ] Check that the Permissions tab displays the Key Owner and Key Users, and allows adding a user to the key.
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
- [ ] Check that sorting works correctly by Label, Type, ID, Issuer, Expires, and Key.
- [ ] Check that sorting works correctly in both ascending and descending order for all columns.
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







