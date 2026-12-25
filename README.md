# Microsoft 365 Admin Lab

![Microsoft 365](https://img.shields.io/badge/Microsoft%20365-Admin%20Center-D83B01?style=flat-square&logo=microsoft&logoColor=white) ![Entra ID](https://img.shields.io/badge/Entra%20ID-MFA-0078D4?style=flat-square) ![Exchange](https://img.shields.io/badge/Exchange-Online-0072C6?style=flat-square) ![Teams](https://img.shields.io/badge/Teams-Admin-6264A7?style=flat-square) ![SharePoint](https://img.shields.io/badge/SharePoint-Online-038387?style=flat-square)

**Portfolio:** [Windows Server & AD Lab](https://github.com/erfannayeb/Enterprise-Windows-Server-Active-Directory-Lab) · **Microsoft 365 Admin Lab** · [IT Helpdesk Ticketing Lab](https://github.com/erfannayeb/IT-Helpdesk-Ticketing-Lab) · [SIEM Homelab (Wazuh)](https://github.com/erfannayeb/Homelab-SIEM-Wazuh)

A hands-on Microsoft 365 administration project covering the five core admin areas required in junior IT support and IT administrator roles. All tasks were completed in a live Microsoft 365 trial tenant (corp.local) using the real admin portals — M365 Admin Center, Microsoft Entra ID, Teams Admin Center, and SharePoint Admin Center.

---

## Project Overview

**Tenant:** corp.local (corplocal740.onmicrosoft.com)  
**Admin portals used:** M365 Admin Center, Microsoft Entra ID, Teams Admin Center, SharePoint Admin Center, Exchange Online  
**Total tasks completed:** 5  
**AI assistance:** Task documentation written with the assistance of Claude AI (Anthropic) to reflect real-world IT admin procedures and terminology.

---

## Skills Demonstrated

- Microsoft 365 user lifecycle management (create, licence, reset, delete, restore)
- Exchange Online shared mailbox creation and permission configuration
- Microsoft Entra ID security configuration (Security Defaults, MFA reset)
- Microsoft Teams policy management (meeting policies, guest access)
- SharePoint Online site creation and permission management (Owner, Member, Visitor)
- DSGVO-relevant security settings (recording disabled, guest access restricted)

---

## Tasks

| # | Area | Admin Portal | Status |
|---|------|-------------|--------|
| 01 | User Management | M365 Admin Center | ✅ Completed |
| 02 | Shared Mailbox | Exchange Online / M365 Admin Center | ✅ Completed |
| 03 | MFA & Security | Microsoft Entra ID | ✅ Completed |
| 04 | Teams Administration | Teams Admin Center | ✅ Completed |
| 05 | SharePoint Permissions | SharePoint Admin Center | ✅ Completed |

---

## Task 01 — User Management

**Portal:** admin.microsoft.com  
**What was done:**
- Created 5 users across Finance, IT, Marketing, HR, and Sales departments
- Assigned Office 365 E5 licences to all users
- Reset password for a user and enabled forced change on next sign-in
- Deleted a user and restored them from the Deleted users list (30-day retention window)

**Key concepts:** User lifecycle management, licence assignment, password reset procedure, account recovery

### Screenshot — Active Users List
![Active Users](screenshots/01-users-list.png)

---

## Task 02 — Shared Mailbox

**Portal:** admin.microsoft.com → Teams & groups → Shared mailboxes  
**What was done:**
- Created shared mailbox: Finance Team (financeteam@corplocal740.onmicrosoft.com)
- Added 2 members (Amirhossein Alipour, Mehran Qosi) with Full Access and Send As permissions
- Verified mailbox appears in the admin center with correct member and permission configuration

**Key concepts:** Shared mailboxes do not require a licence under 50GB, Full Access vs Send As permissions, department email management

### Screenshot — Finance Team Shared Mailbox
![Shared Mailbox](screenshots/02-shared-mailbox.png)

---

## Task 03 — MFA & Security

**Portal:** entra.microsoft.com  
**What was done:**
- Located Security Defaults via Entra ID Properties tab
- Enabled Security Defaults — enforces MFA for all users and blocks legacy authentication
- Reset MFA registration for a user (Hasti Shokri) — simulating the procedure followed when a user loses their phone or gets a new device
- Verified "Your organization is currently using security defaults" confirmation

**Key concepts:** Security Defaults vs Conditional Access, MFA reset procedure for helpdesk agents, legacy authentication blocking

### Screenshot — Security Defaults Enabled
![Security Defaults](screenshots/03-security-defaults.png)

---

## Task 04 — Teams Administration

**Portal:** admin.teams.microsoft.com + teams.microsoft.com  
**What was done:**
- Created IT Department team with 5 members
- Created 3 channels: Announcements, Incidents, Projects
- Configured meeting policy: disabled Meeting recording and Transcription (DSGVO compliance)
- Disabled Guest access to prevent external users from joining company teams

**Key concepts:** Teams meeting policies, DSGVO-compliant recording settings, guest access control, channel management

### Screenshot — IT Department Team with Channels and Members
![Teams Administration](screenshots/04-teams-admin.png)

---

## Task 05 — SharePoint Permissions

**Portal:** SharePoint Admin Center + SharePoint site  
**What was done:**
- Created IT-Department SharePoint team site
- Configured permission levels for 3 users:
  - Owner — full control including managing permissions
  - Member — can edit content but cannot change permissions
  - Visitor — read-only access
- Created IT Policies document library
- Uploaded a sample policy document to verify access controls

**Key concepts:** Owner vs Member vs Visitor permission levels, document library management, role-based access control in SharePoint

### Screenshot — IT Policies Document Library
![SharePoint](screenshots/05-sharepoint-permissions.png)

---

## Tools & Technologies

`Microsoft 365 Admin Center` `Microsoft Entra ID` `Exchange Online` `Teams Admin Center` `SharePoint Online` `Security Defaults` `MFA` `DSGVO / GDPR`

---

## Related Projects

- [IT Helpdesk Ticketing Lab](https://github.com/erfannayeb/IT-Helpdesk-Ticketing-Lab) — Jira Service Management helpdesk simulation with 10 documented tickets
- [Enterprise Windows Server & Active Directory Lab](https://github.com/erfannayeb/Enterprise-Windows-Server-Active-Directory-Lab) — pfSense, Windows Server 2022, AD, GPOs, VLANs

---

## More from my portfolio

| Project | Focus |
|---|---|
| [Windows Server & AD Lab](https://github.com/erfannayeb/Enterprise-Windows-Server-Active-Directory-Lab) | pfSense, Windows Server 2022, Active Directory, GPO, VLANs, OpenVPN |
| [IT Helpdesk Ticketing Lab](https://github.com/erfannayeb/IT-Helpdesk-Ticketing-Lab) | Jira Service Management, ITIL ticket lifecycle, SLAs |
| [SIEM Homelab (Wazuh)](https://github.com/erfannayeb/Homelab-SIEM-Wazuh) | Wazuh SIEM, attack simulation, detection, MITRE ATT&CK |

**Erfan Nayeb Aghaei** · Bochum, Germany · [LinkedIn](https://www.linkedin.com/in/erfan-nayeb-aghaei/) · [GitHub](https://github.com/erfannayeb)
