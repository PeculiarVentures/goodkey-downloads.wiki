## Goodkey defines three main roles within an organization:

### Admin

Has full control over the organization.

Can:

- Create and delete teams.

- Rename the organization.

- Connect Slack.

Access all other features and permissions (including key creation, tokens, certificate import, audit logs, etc.).

### Security Officer

Can:

- Create an organization.

- Create CSRs, keys, tokens, and update tokens.

- Create and import certificates.

Limitations:

- Cannot view the organization’s audit log (the tab is visible, but data is not accessible).

- Cannot manage teams.

### Member

Can:

- Create an organization, CSRs, keys, and tokens.

- Update tokens.

- View all key-related information, including logs.

Limitations:

- Cannot open a token (receives an error when attempting to do so).

- Cannot create or import certificates.

- Cannot connect Slack.

- No access to the organization’s audit log tab.

- Cannot manage teams.

------

### Key-Specific Permissions

Each cryptographic key in Goodkey has its own permission structure, allowing you to distribute responsibilities and reduce security risks:

## Owner

- Has full control over the key's settings and assigned roles. Ownership can be assigned to an individual user or to the organization. If the key is owned by the organization, the Security Officer or Admin can act with owner privileges.

## Approver

- Authorizes sensitive operations involving the key (e.g., signing critical code or decrypting highly confidential files). This role adds a vital layer of control and accountability in the security workflow.

## Auditor

- Can view logs of key operations to ensure compliance and detect suspicious activity quickly.

## Operator

- Executes cryptographic operations (such as signing or encrypting data) but cannot approve operations or modify key settings. This helps maintain a clear separation of duties.
