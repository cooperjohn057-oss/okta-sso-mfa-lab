# Okta Workforce Identity Lab: Cooper
Designed and configured Okta single sign-on (SSO), group-based access, and multi-factor authentication (MFA) for Cooper, a fictional 8-person company. I built a SAML app integration, an MFA policy for the Finance team, and a network rule that blocks contractors outside an approved location, then tested 7 access scenarios to confirm each control works.
## Table of Contents
- [Objectives](#objectives)
- [Environment](#environment)
- [Company Setup](#company-setup)
- [Build](#build)
  - [1. Okta Org](#1-okta-org)
  - [2. Groups](#2-groups)
  - [3. Users](#3-users)
  - [4. SAML App: Cooper Finance Portal](#4-saml-app-cooper-finance-portal)
  - [5. Bookmark App: Cooper Employee Handbook](#5-bookmark-app-cooper-employee-handbook)
  - [6. Finance MFA Policy](#6-finance-mfa-policy)
  - [7. Contractor Network Rule](#7-contractor-network-rule)
- [Access Matrix](#access-matrix)
- [Testing: 7 Access Scenarios](#testing-7-access-scenarios)
- [Screenshots](#screenshots)
- [Security Considerations](#security-considerations)
- [Lessons Learned](#lessons-learned)
- [Skills Demonstrated](#skills-demonstrated)
- ---
 
## Objectives
- Centralize employee sign-in through Okta SSO
- Grant app access by **group**, not by individual user
- Require **MFA every time** Finance users open the finance app
- Deny **contractor** sign-ins from outside an approved network
- Prove each control works with structured testing
 
## Environment
| Component | Details |
|---|---|
| Identity provider | Okta Workforce Identity (Integrator Free Plan) |
| SSO protocol | SAML 2.0 |
| Authenticators | Password, Okta Verify |
| Test SAML app | RSA SAML Test Service Provider (Okta App Catalog) |
| Users / Groups | 8 users, 4 groups |
 
## Company Setup
| Name | Title | Group |
|---|---|---|
| Maria Lopez | Sales Manager | Sales |
| Dev Patel | Account Executive | Sales |
| Grace Kim | Controller | Finance |
| Tom Becker | AP Specialist | Finance |
| Aisha Bello | IT Manager | IT |
| Leo Grant | Help Desk Analyst | IT |
| Sam Ortiz | Contract Developer | Contractors |
| Nina Shah | Contract Designer | Contractors |
 
## Build
 
### 1. Okta Org
- Created a free Okta Integrator org under Okta Workforce Identity
- Activated the admin account and enrolled Okta Verify for the administrator
 
### 2. Groups
Created 4 groups in **Directory → Groups**, each with a one-line description of its purpose:
 
| Group | Description |
|---|---|
| Sales | Sales team: access to general employee apps |
| Finance | Finance department: access to finance apps, MFA required |
| IT | IT department: administrative and finance app access |
| Contractors | External contractors: restricted to the approved network |
 
### 3. Users
- Created 8 users in **Directory → People** and placed each in their department group
- Used plus addressing on my own domain so every activation email reached one inbox
- Set initial passwords with **"User must change password on first login"** enabled, matching a real new-hire process
 
### 4. SAML App: Cooper Finance Portal
- Added the **RSA SAML Test Service Provider** from the Okta App Catalog and named it **Cooper Finance Portal**
- Assigned it to the **Finance** and **IT** groups (group-based assignment, not individual users)
- Verified SAML SSO: users sign in once to Okta and open the app without a second login
 
### 5. Bookmark App: Cooper Employee Handbook
- Added a **Bookmark App** named **Cooper Employee Handbook**
- Assigned it to **Sales, Finance, and IT**, but not Contractors
- Result: each group sees a different set of app tiles on the Okta dashboard
 
### 6. Finance MFA Policy
- Confirmed **Okta Verify** is enabled in **Security → Authenticators**
- Created an app sign-in policy, **"Finance apps: MFA every time"**, in **Security → Authentication Policies**
- Rule: **IF** user is in group **Finance**, **THEN** allow access with **2 factor types**, prompted **every time** they sign in to the app
- Applied the policy to **Cooper Finance Portal**
 
### 7. Contractor Network Rule
- Created an IP network zone, **"Cooper Office,"** in **Security → Networks**
- Created a **Global Session Policy** named **"Contractors"**, scoped to the Contractors group, with two rules:
  1. **IF** IP is **not in** Cooper Office → **Deny**
  2. **IF** IP **is in** Cooper Office → **Allow**, with MFA required
- **Why a Global Session Policy:** it controls signing in to Okta itself, so it applies before the user reaches any app. An app sign-in policy wouldn't work here, because Contractors aren't assigned to the Finance Portal.
## Access Matrix
| Group | Employee Handbook | Finance Portal | MFA | Network Restriction |
|---|:---:|:---:|---|---|
| Sales | ✅ | ❌ | Default policy | None |
| Finance | ✅ | ✅ | Every time for Finance Portal | None |
| IT | ✅ | ✅ | Default policy | None |
| Contractors | ❌ | ❌ | Required at sign-in | Cooper Office only |
## Testing: 7 Access Scenarios
| # | Scenario | Expected Result | Actual Result | Pass |
|---|---|---|---|:---:|
| 1 | New user (Dev Patel) signs in for the first time | Prompted to change password | Prompted to change password | ✅ |
| 2 | Sales user (Maria Lopez) views dashboard | Sees Employee Handbook only | Handbook only | ✅ |
| 3 | Sales user tries to reach Finance Portal | Access denied (not assigned) | Denied | ✅ |
| 4 | Finance user (Grace Kim) opens Finance Portal | Okta Verify prompt, then SAML SSO | MFA prompted, signed in | ✅ |
| 5 | IT user (Aisha Bello) opens Finance Portal | Access granted via IT group | Access granted | ✅ |
| 6 | Contractor (Sam Ortiz) signs in from Cooper Office IP | Allowed after MFA; no app tiles | Allowed, empty dashboard | ✅ |
| 7 | Contractor (Nina Shah) signs in from outside the zone | Denied at Okta sign-in | "Unable to sign in"; deny logged in System Log | ✅ |
## Screenshots
Add screenshots to an `images/` folder in this repo and link them here: 
Each result was confirmed in **Reports → System Log**, which records the matched policy rule, IP address, and outcome for every sign-in.
```markdown
![01 Admin Console](images/01-admin-console.png)
![02 Groups](images/02 Groups.png)
![03 8 Test Users](images/03 8 Test Users.png)
![04 Connecting a SAML App with single sign on](images/04 Connecting a SAML App with single sign ony.png)
![05 Second App for Everyone](images/05 Second App for Everyone.png)
![06 Required MFA for Finance](images/04 Connecting a SAML App with single sign ony.png)
```
 
## Security Considerations
- **Location alone is not a strong control.** IP addresses change, and VPNs or mobile networks can make a user appear somewhere else. In a real deployment I would pair the network rule with MFA (as done here) and device checks, such as Okta device assurance policies.
- **Least privilege by default:** contractors receive no app assignments unless one is explicitly needed.
- **Group-based assignment** makes access easy to audit and lets offboarding happen with a single group removal.
 
## Lessons Learned
- **Global Session Policy vs. app sign-in policy:** the global policy governs signing in to Okta itself; app sign-in policies govern individual apps. Choosing the right layer was the key design decision for the contractor rule.
- **Rule order matters:** Okta evaluates rules top-down, so specific rules must sit above broader ones.
- **"Unable to sign in" is intentionally vague** to avoid revealing account details to attackers. The System Log is where the real reason appears.
- Testing **denied** scenarios is as important as testing successful ones.
 
## Skills Demonstrated
`Okta Workforce Identity` · `IAM` · `SSO` · `SAML 2.0` · `MFA` · `Okta Verify` · `Group-Based Access Control` · `Authentication Policies` · `Global Session Policy` · `Network Zones` · `Least Privilege` · `Access Testing` · `System Log Analysis`
