Goodkey defines three main roles within an organization:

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

