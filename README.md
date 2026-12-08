# Active Directory + Okta IAM Lab

I built a self-hosted identity and access management lab: a Windows Server domain controller, a domain-joined Windows 11 admin workstation, role-based access to file shares, Group Policy, and an Okta org with MFA. Then I tested that access follows group membership and ran a simulated access review on 40 accounts.

Everything runs on one mini PC under Proxmox. This README documents what I built, what I tested, what broke, and how I fixed it.

## TL;DR / what I found

- Built an AD + Okta MFA lab on Proxmox for a fictional company, Harborview Logistics: 40 users, 20 role-based groups, department file shares, and group-based app assignment.
- Access tests confirmed that rights follow group membership on both the file shares and Okta. Removing a user from a group did not cut off an already open session, so offboarding has to end sessions, not just change group membership.
- A review of all 40 accounts found a terminated employee still enabled, two contractors who logged in after their end dates (one still holding admin rights), leftover Domain Admins access on a help desk account, and permission creep from role changes and temporary access.

> **Status:** Completed (scoped). The directory, shares, GPO, Okta MFA, access tests, and the 40-account access review are done. Remediating findings in Active Directory and Okta AD Agent sync are optional follow-ons, not required for this project to stand as finished. See [Where it stands](#where-it-stands).

---

## What I built

- **A Windows Server 2022 domain controller** (Server Core, no GUI) for `lab.local`, with DNS, running as a VM on Proxmox.
- **A Windows 11 Enterprise client**, domain-joined, managed through RSAT (Active Directory Users and Computers, Group Policy Management) and reachable over OpenSSH.
- **A directory for a fictional company, "Harborview Logistics":** 4 OUs (Finance, HR, IT, Security Groups), 20 role-based security groups, and 40 users with realistic job titles and memberships. I created the first user and groups by hand in ADUC, then added the rest through PowerShell.
- **Department file shares** (`\\DC01\Finance`, `\\DC01\HR`, `\\DC01\IT`) where NTFS permissions are granted only to that department's group. I built Finance by hand in the GUI, then set up HR and IT with PowerShell.
- **A GPO** linked to the Finance OU that maps the Finance share to `Z:` at logon.
- **An Okta org** (Integrator Free Plan) with MFA via Okta Verify, three groups mirroring AD, six users, and two apps assigned to the Finance group only.
- **A simulated access review dataset:** 40 accounts with job titles, managers, employment type, last login, systems, group memberships and business justifications, seeded with the kinds of problems a real review exists to catch.

---

## Architecture

```
                     Proxmox Host (HP EliteDesk 800 G2 Mini)
  +--------------------------------------------------------------+
  |  DC01                         Client                         |
  |  Windows Server 2022 Core     Windows 11 Enterprise          |
  |  Domain controller + DNS      Domain-joined                  |
  |  lab.local                    RSAT (ADUC / GPMC) + OpenSSH   |
  +--------------------------------------------------------------+
                                |
                                v
                       Okta (Integrator Free)
                       Groups mirrored by hand
                       MFA with Okta Verify
```

**Why Server Core:** I ran the DC without a desktop GUI for a smaller footprint and a smaller attack surface. I administer it remotely from the Windows 11 client with RSAT, the way admins manage DCs from a workstation instead of signing in to the server.

---

## Access model

Access is assigned to groups, never to individuals.

- **OUs** organize users by department and scope Group Policy. They don't grant access.
- **Security groups** (for example `Finance-Users`, `Finance-Managers`, `Payroll-Processors`, `HRIS-Admins`, `IT-Helpdesk`, `Server-Admins`) carry the permissions.
- **File shares** are open at the share level, and NTFS does the gatekeeping: inheritance removed, and only Administrators, SYSTEM and the department's `-Users` group (Modify) can get in.
- **Group Policy** decides who receives a setting. The `Finance - Map Share` GPO is linked to the Finance OU, so Finance users get the mapped Finance drive (`Z:`), but only members of `Finance-Users` can open the share.
- **Okta** has no OUs, so access there is driven by groups. I mirrored `Finance-Users`, `HR-Users` and `IT-Users` by hand and assigned two apps to the Finance group.

---

## Results

I tested that access follows group membership, on both the Windows side and the Okta side.

| Test | Expected | Result |
|---|---|---|
| Finance user (`premington`) opens `\\DC01\Finance` | Allowed | Allowed |
| Same user opens `\\DC01\HR` | Denied | Access is denied |
| Removed from `Finance-Users`, fresh login opens `\\DC01\Finance` | Denied | Access is denied |
| Added back to `Finance-Users`, fresh login | Allowed | Allowed |
| Finance user signs in at the console | Mapped Finance drive appears and opens | Appears and opens |
| HR user signs in at the console | No Finance mapped drive | No Finance drive |
| Finance user signs in to Okta | Assigned apps appear | Two apps appear |
| HR user signs in to Okta | No apps | Empty dashboard |

**Evidence (embedded):**

![Denied access after group removal](screenshots/premington_denied_access.png)
*`lab\premington` after removal from `Finance-Users`: `dir Z:\` returns path not found, and `dir \\DC01\Finance` returns Access is denied.*

![Finance user Okta apps](screenshots/premington_oktaapps.png)
*`premington` Okta dashboard showing the two Finance-assigned apps.*

![HR user Okta apps](screenshots/bcastellano_oktaapps.png)
*`bcastellano` (HR) Okta dashboard with no assigned apps.*

---

## Access review

I reviewed all 40 accounts as if I were the access reviewer: for each one I checked job title, manager, employment type, last login, systems and group memberships against the business justification, then recorded a decision, what to remove, who owns the decision, and why. The workbook is in [`docs/Harborview_Access_Review.xlsx`](docs/Harborview_Access_Review.xlsx).

| Decision | Accounts |
|---|---|
| Keep | 32 |
| Modify access | 3 |
| Remove access | 1 |
| Disable account | 3 |
| Escalate | 1 |

**What I found**

| Account | Issue | Decision |
|---|---|---|
| Wesley Crane | Terminated 2026-08-14, account still enabled (offboarding gap) | Disable account |
| Derek Vance | Contractor ended 2026-06-30, logged in 2026-09-12 after the end date | Disable account, investigate activity |
| Maya Ortega | Contractor ended 2026-09-30, logged in 2026-10-21 with admin access (IT-Admins, Network-Ops) | Disable account, review admin activity since contract end |
| Ian Pruitt | Help Desk Technician (IT) still in Domain Admins from a 2025 project | Remove Domain Admins and AD Admin Console, keep IT-Helpdesk |
| Sam Delgado | Kept manager and admin access from covering a 2024 leave | Modify: remove Finance-Managers, Expenses-Approvers, ERP-Finance (Admin), Payroll |
| Jordan Ellis | Moved from Finance to HR, still holds Finance access | Modify: remove Finance-Users, Finance-Reports, Expenses-Approvers, ERP-Finance, Expense Portal |
| Ruth Calloway | HR generalist with leftover payroll access from a one-time correction | Modify: remove Payroll-Processors and Payroll |
| Heidi Lawson | No login since 2026-02-03 | Escalate to manager; disable if unused |
| Ryan Kowalski | Intern with password-reset rights | Keep, limited to standard users, time-limited, manager attestation |

**Workbook completeness:**

- All 8 non-Keep decisions have a Decision Owner recorded.
- 31 of 32 Keep rows still have a blank Decision Owner (only Ryan Kowalski / U038 names `Nia Thompson`). These are the standard retain cases where access matches role; filling the owner column is the remaining attestation step.

**What I learned**

- Departed contractors and terminated employees were the highest risk: enabled accounts, and in two cases logins after the end date. Those need an investigation, not just a disable.
- Movers (Jordan) and temporary access (Sam, Ruth, Ian) are the usual source of permission creep. Access that was granted for a reason needs an end date.
- Every decision needs a specific rationale and a named owner. "Active employee, access matches role" is not enough on its own.
- My first pass had gaps (blank owners, vague rationales, Ruth marked Keep). I corrected the non-Keep rows after a second look; Keep-row owners are still incomplete.

Optional next step (not required to call the project done): remediate the findings in AD with before/after group exports.

---

## Problems I hit and how I fixed them

- **RSAT would not install on the client (`0x800f0950`).** The client could not pull Features-on-Demand payloads from Windows Update. I ruled out a WSUS redirect and edition restrictions, and it resolved after a full Windows Update cycle. The fallback I documented is installing from the Features-on-Demand ISO with `-Source` / `-LimitAccess`. I also learned RSAT is only a remote GUI; AD can be fully managed from the DC with PowerShell.
- **Proxmox thin-pool exhaustion paused my VMs (I/O errors).** The LVM-thin pool (about 49 GB on a 120 GB SSD) was oversubscribed: thin-provisioned disks plus snapshots that included RAM state filled the pool. I confirmed it with `lvs` / `vgs`, freed space by clearing orphaned snapshot volumes and extending the pool, then fixed the root cause by adding a 256GB NVMe drive, creating a new thin pool, and migrating the VM disks. Usage on the new pool dropped to about 20%.
- **RAM allocation.** Giving a VM 14 GB on a 16 GB host stopped it from booting. I settled on DC 4 GB and client 8 GB, leaving about 2 GB for the host.
- **ADUC rejected my login.** I was signed in with a local account, which has no standing in the domain. Domain administration needs a domain account (`lab\Administrator`).
- **SSH to the client timed out.** `sshd` was listening on port 22 and the firewall rule was enabled and set to Allow, but its profile was Private only. A domain-joined machine uses the Domain profile, so the rule never applied. I fixed it with `Set-NetFirewallRule -Name OpenSSH-Server-In-TCP -Profile Domain,Private`, and confirmed with `Test-NetConnection` instead of ping, which Windows blocks by default.
- **A user removed from a group could still open the folder.** After removing a test user from `Finance-Users`, `dir` on the share still listed files. AD showed the removal was correct, and a session listing on the DC confirmed the connection was really hers. Windows builds a login's group list when the login is created, so an existing login kept the old access. A brand-new login was denied. Offboarding should also end open sessions, and tests need a fresh login.
- **The client ran out of disk space and Extend Volume was greyed out.** The virtual disk had already been enlarged, but a 917 MB recovery partition sat between `C:` and the free space. I disabled the Windows Recovery Environment, deleted that partition with `diskpart` after confirming its type, extended `C:`, and re-enabled recovery.

---

## Where it stands

| Area | Status |
|---|---|
| Infrastructure: Proxmox, NVMe storage, DC, client, DNS, domain join, RSAT, SSH | Done |
| Access model: OUs, groups, 40 users, shares, NTFS, GPO | Done |
| Okta: org, MFA, groups, users, group-based app assignment | Done |
| Access verification tests (allow, deny, remove, re-add, Okta apps) | Done |
| Access review: 40 accounts reviewed, findings documented | Done (Keep-row Decision Owners still incomplete in the workbook) |
| Remediate findings in AD, before/after evidence | Optional follow-on |
| AD Agent sync from AD to Okta | Deferred (optional) |

**About the sync:** I mirrored users into Okta by hand. The Okta AD Agent needs a domain-joined Windows Server host with at least 8 GB of RAM, which doesn't fit alongside the current VMs, so I deferred it. In production, users would come from an HR-driven joiner/mover/leaver workflow and sync automatically.

---

## Skills demonstrated

- Active Directory design and administration (Server Core, PowerShell, RSAT)
- Bulk provisioning of OUs, groups and users with PowerShell
- Role-based access control and least privilege with NTFS and security groups
- Group Policy
- Okta group-based app assignment and MFA enrollment
- Access verification: allow, deny, removal and re-add testing
- Access reviews: joiner/mover/leaver risks, privileged access, decision owners and rationale
- Proxmox administration: VMs, LVM-thin storage, disk migration, resource allocation
- Troubleshooting from symptoms to root cause (see above)

No PowerShell scripts are checked into this repository. Provisioning was done in the lab; this repo holds the write-up, screenshots, and the access-review workbook.

---

## Repository structure

```
.
├── README.md
├── screenshots/                   # access tests, Okta dashboards
└── docs/
    └── Harborview_Access_Review.xlsx   # completed review of 40 accounts
```

All people and the company in the dataset are fictional.
