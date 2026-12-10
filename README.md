# PeopleSphere HR | Enterprise IAM Lab

<img src="https://www.image2url.com/r2/default/images/1796936611473-f028fd6c-38dd-4cf5-91d5-126e47ef62cd.png" alt="image" />

**Author:** Ikechukwu Alexander Onwuanaibe  
**Focus:** Hybrid identity, automated lifecycle management, and access governance

## Project overview

I built PeopleSphere HR as a custom HR application and authoritative source for employee lifecycle events in a hybrid Microsoft identity lab. The project demonstrates how HR changes can drive identity provisioning into on-premises Active Directory and Microsoft Entra ID, while controlling access to the HR application itself.

## Architecture

| Stage | Component | Function |
|---|---|---|
| 1 | PeopleSphere HR | Authoritative HR lifecycle events |
| 2 | Microsoft Graph | SCIM bulk upload |
| 3 | Entra inbound provisioning | Processes employee identity data |
| 4 | Entra provisioning agent | Writes to on-premises AD |
| 5 | Active Directory | Stores domain accounts |
| 6 | Entra Connect | Synchronizes identities to Entra ID |
| 7 | Microsoft Entra ID | Provides OIDC authentication and app roles |

The application runs locally on Node.js. Entra ID authenticates HR users, while a separate certificate-authenticated application identity submits employee lifecycle events. The provisioning agent writes to AD, and Entra Connect synchronizes directory changes to the cloud.

## PeopleSphere HR Dashboard

![<img src="https://www.image2url.com/r2/default/images/1796935393027-d1018757-ab9f-4608-ac2e-50c24cdaab6e.png" alt="image" />)

## Technologies

- Microsoft Entra ID, OIDC, app registrations and enterprise applications
- Microsoft Graph API, API-driven inbound provisioning and SCIM
- Windows Server Active Directory, Entra provisioning agent and Entra Connect
- Node.js, Express, MSAL, JavaScript and PowerShell
- Git and GitHub

## Automated Joiner, Mover and Leaver (JML)

| Event | HR action | Intended identity outcome |
|---|---|---|
| Joiner | Create employee | Create AD account and synchronize to Entra ID |
| Mover | Update title or department | Update mapped attributes in AD and Entra ID |
| Leaver | Terminate employee | Submit inactive status for account disablement according to provisioning mappings |

<img src="https://www.image2url.com/r2/default/images/1796936908068-bac5ba54-2d7c-436d-b477-a2d1360ed6c5.png" alt="image" />

Stable employee identifiers correlate lifecycle events with the same identity. Dry-run mode generates simulated events without sending them to Graph. Live mode uses the configured provisioning endpoint and certificate. HTTP 202 indicates acceptance, not completed provisioning; downstream logs and directory records must be checked.

## Role-based access control

| Entra app role | Authorization |
|---|---|
| HR.Admin | Create, update and terminate employees; view audit information |
| HR.Viewer | View and search employee records without modification |
| HR.Auditor | Read provisioning and audit logs |
| No recognized role | Access denied |

Roles are assigned through groups in the OIDC enterprise application and enforced by the application's authorization logic. The provisioning client is separate from interactive sign-in.

## Security controls

- Certificate-based app-only Graph authentication; no Graph client secret required.
- Application permissions used in the lab: SynchronizationData-User.Upload and ProvisioningLog.Read.All.
- OIDC state and nonce validation, session controls and server-side authorization.
- Explicit dry-run and live settings, domain filtering and identity mapping checks.
- Persistent local storage, provisioning queue and audit trail; bounded retry handling.
- Secrets, private keys, tenant-specific IDs, employee data and configuration files are excluded from this portfolio.

## Validation results

These results were observed during the lab, not independently reproduced by this portfolio repository.

| Test | Result |
|---|---|
| OIDC sign-in | Passed |
| Graph certificate authentication | Passed |
| SCIM connection and provisioning | Passed |
| Joiner creation in AD and Entra ID | Passed |
| Mover attribute update in AD and Entra ID | Passed |
| Leaver dry-run inactive payload | Passed |
| HR Administrator authorization | Passed |
| HR Viewer read-only authorization | Passed |
| HR Auditor authorization | Passed |
| Unassigned role access denial | Passed |
| Automated regression tests following RBAC upgrade | 16 passed, 0 failed |
| npm audit at time of test | 0 reported vulnerabilities |

## Break-fix scenarios

| Issue | Troubleshooting and resolution |
|---|---|
| OIDC invalid_client | Corrected the configured client secret value for the OIDC registration. |
| OIDC nonce mismatch | Updated the authorization code exchange to use the session nonce. |
| Dependency vulnerability | Updated MSAL and adjusted certificate thumbprint configuration; reran checks and tests. |
| No provisioning activity | Checked the running application, configuration, local queue, Graph response and Entra provisioning logs. |
| Excessive application access | Replaced email-based administrator checks with recognized Entra app roles and validated the authorization matrix. |
| Local data disappearing | Configured a stable local data directory rather than relying on temporary hosting storage. |

## Lab boundaries

This is a personal, non-production IAM engineering lab. The application runs locally on port 3001; it is not a publicly hosted HR service. Directory operations should be tested only against authorized lab accounts. Production adoption would require additional operational controls, durable multi-instance storage, monitoring, backup and recovery, reconciliation and security review.

## Key takeaways

The project demonstrates practical identity lifecycle automation, hybrid directory synchronization, application integration, least-privilege access design, certificate authentication, troubleshooting and validation of downstream provisioning outcomes.

## Lab screenshots

The following evidence illustrates the integration and validation steps. Screenshots should contain only sanitized lab information.

### OIDC configuration

![OIDC configuration](screenshots/AUTH.webp)

### Certificate authentication

![Certificate authentication](screenshots/cert.webp)

### Inbound AD provisioning

![Inbound AD provisioning](screenshots/INBOUND.webp)

### Inbound provisioning configuration

![Inbound provisioning configuration](screenshots/INBOUND%281%29.webp)

### Provisioning client

![Provisioning client](screenshots/OUTBOUND.webp)

### API permissions

![API permissions](screenshots/API.webp)

### Microsoft Graph configuration

![Microsoft Graph configuration](screenshots/GRAPH.webp)

### App-only Graph authentication

![App-only Graph authentication](screenshots/AUTH%20GRAPH.png)

### Backend certificate

![Backend certificate](screenshots/CERT%2022.webp)

### Provisioning logs

![Provisioning logs](screenshots/PROV.LOG.webp)

### Application data

![Application data](screenshots/APPDATA.webp)

### SCIM integration

![SCIM integration](screenshots/scim%20.webp)

### Local application port

![Local application port](screenshots/port.webp)

### Troubleshooting

![Troubleshooting](screenshots/ERROR.webp)

### Entra application roles

![Entra application roles](screenshots/APPROLES.webp)

### Group-based role assignments

![Group-based role assignments](screenshots/HR%20APP%20ROLES.webp)

### Application upgrade

![Application upgrade](screenshots/UPGRADE.webp)

### Upgrade validation

![Upgrade validation](screenshots/UPGRADE%202.webp)

### RBAC upgrade

![RBAC upgrade](screenshots/UPGRADE%203.webp)

### Regression testing

![Regression testing](screenshots/UPGRADE%205.webp)
