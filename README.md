# Technical Pre-Screen: Review of novel logs from Beltryx's Passwyrm SSO Platform
## Your Task

These logs cover one month of Passwyrm activity (more details about passwyrm below). There are anomalies in this dataset for you to find. You may find zero, one, or you may find more. We don't care how many you find! We care about how you address hard problems.  

This exercise is intended to replace a live technical screen. It is **not** meant to take more than **1 to 1.5 hours** of your time. In fact we recommend time-boxing one hour to triage the data, and no more than 30 minutes documenting your findings. **We do not expect anyone to find every anomaly.** Use whatever tools you are comfortable with, including AI tools. We use AI every day, so we developed this exercise to specifically be resilient to AI-use. We just ask that you're honest about ***how*** you approached the problem. 

### Deliverable

Please submit a **one-page report** (PDF or markdown) that includes:

1. **Approach** — How did you triage and analyze the logs? What tools or techniques did you use? How did you approach the ambiguous problem? 
2. **Findings** — What did you find that was suspicious or anomalous? For each finding, explain why it stood out.
3. **Prioritization & Recommendations** — If you found more than one anomaly, rank them by severity. For each, suggest a recommended action (e.g., force a password reset, initiate an incident, notify another team, have a conversation with the employee).
---
## Background

Belvryx is a widget supply-chain analytics SaaS company with approximately 100 employees distributed globally across the United States, Canada, Ireland, India, Singapore, and Australia. Belvryx is a fully remote company with no physical offices.

All employee authentication is managed through **Passwyrm**, Belvryx's identity provider (IDP). Passwyrm is a proprietary, internally-developed IDP used exclusively by Belvryx. There is no public documentation for Passwyrm — everything you need to know is described below.

## The Data

You have been provided with one calendar month (March 2026) of Passwyrm authentication logs. The data is provided in **two identical formats**:

- **`passwyrm_logs.json`** — JSON array of log entries, sorted chronologically
- **`passwyrm_logs.db`** — SQLite database with a single `logs` table containing the same data

**Use whichever format you prefer. They are identical.**

## Log Schema

Each log entry contains the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `timestamp` | string | ISO 8601 timestamp with timezone |
| `session_id` | string or null | Session identifier. Null for failed authentication attempts |
| `user_name` | string | Employee email address (`user@belvryx.com`) |
| `job_family` | string | Employee's role category (see below) |
| `event_type` | string | The type of event (see below) |
| `outcome` | string | `success` or `failure` |
| `ip_address` | string | Source "IP" address (all IPs are non-routable)|
| `asn` | string | Network provider / ASN associated with the IP |
| `is_vpn` | boolean | Whether the connection was made over a VPN |
| `device_id` | string | Unique device fingerprint |
| `platform` | string | Browser and OS in `Browser\|OS` format (e.g., `Chrome\|MacOS`) |
| `app` | string or null | Application accessed. Only populated for `APP_ACCESS` events |
| `country` | string | Country code of the source IP |

## Event Types

| Event | Description |
|-------|-------------|
| `SSO_LOGIN` | Login to the Passwyrm SSO platform |
| `SSO_LOGOUT` | Logout from the Passwyrm SSO platform |
| `PUSH_SENT` | MFA push notification sent to user's device |
| `MFA_AUTH` | MFA authentication result (always follows a `PUSH_SENT`) |
| `MFA_REMOVE` | An MFA factor was removed from the account |
| `MFA_ADD` | A new MFA factor was added to the account |
| `PASSWORD_CHANGE` | User-initiated password change |
| `APP_ACCESS` | An application was accessed through SSO |

### Authentication Flow

A successful login follows this sequence:

1. `SSO_LOGIN` (success)
2. `PUSH_SENT` (success)
3. `MFA_AUTH` (success)
4. Session is established (valid for 8 hours)

All `APP_ACCESS` events within the session window share the same `session_id`. MFA is only required at login, not for individual app accesses. When a session expires, the user must re-authenticate.

Failed login attempts (`SSO_LOGIN` with outcome `failure`) do not generate a session. If `MFA_AUTH` fails, the session is discarded.

## Job Families

| Job Family | Code |
|------------|------|
| Engineering | `eng` |
| Finance | `finance` |
| Human Resources | `hr` |
| IT / Administration | `it` |
| Executive | `exec` |

## Applications

| Application | Description | Typical Access |
|-------------|-------------|----------------|
| Email | Company email platform | All employees |
| Chat | Internal messaging and collaboration | All employees |
| Git Version Control | Source code repository and version control | Engineering |
| Cloud Console | Cloud infrastructure management | Engineering |
| CI/CD | Continuous integration and deployment pipeline | Engineering |
| LLM Tool | AI/LLM development and prompt platform | Engineering |
| Finance Tool | Core financial management system | Finance |
| Expense Tool | Employee expense reporting and approval | Finance, HR |
| Billing Portal | Customer billing and invoicing | Finance |
| Bank Account | Corporate banking portal | Finance |
| HR InfoSys | Human resources information system | HR |
| Talent Portal | Recruiting and applicant tracking | HR |
| Benefit Tool | Employee benefits management | HR |
| IAM Console | Identity and access management administration | IT |
| MDM Console | Mobile device management | IT |
| EDR Console | Endpoint detection and response | IT |
| Service Tickets | IT service desk and ticketing | IT |
| BI Dashboard | Business intelligence and analytics | Executive |
| Board Portal | Board of directors document and meeting portal | Executive |
| Spreadsheets | Executive reporting spreadsheets | Executive |

## Network Notes

- This is a parallel universe, you'll notice there are exclusively non-routable IPs in the dataset. You're not expected to do any enrichment. 
- Passwyrm tries to identify VPN traffic, `is_vpn: true` is ***mostly*** accurate.
- Employees work from home and connect via residential ISPs or mobile carriers.
- Beltryx only issues MacBooks but has a BYOD mobile device policy. 


---
### Verification
There is no reason you HAVE to verify the files. This isn't a hint or clue but because this is a security interview, here are SHA256 hashes for the provided files are included below (if you happen to want them): 
d7c06a94ebcfce391dbd7829c84a75044d74ffbc804c8a530f713bce8144e4c0  passwyrm_logs.db
87f610d07003b024d643ecc87e52dd8489c426a73fb33e1f0897d2f7fb72d1cc  passwyrm_logs.json