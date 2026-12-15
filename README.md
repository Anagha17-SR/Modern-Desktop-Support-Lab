# Modern Desktop Support & Endpoint Management Lab

**Windows 11 | PowerShell | IT Troubleshooting | Software Management | Networking | Remote Support**

## Project Overview

This self-directed home lab demonstrates common tasks performed by an entry-level IT Support Technician, Help Desk Analyst, or Desktop Support Technician. I used a Windows 11 virtual machine to practise investigating technical issues, applying fixes, and verifying results with Windows administration tools and PowerShell.

All technical incidents were **simulated in my own lab**, not performed on production or employer systems.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Virtualization | Oracle VirtualBox |
| Operating system | Windows 11 Enterprise Evaluation, version 26H2 |
| Virtual machine | `Windows 11-DesktopSupport` |
| Local administrator | `LabAdmin` |
| Networking | VirtualBox NAT; guest IPv4 `10.0.2.15` during testing |
| Tools | PowerShell, Task Manager, Event Viewer, Reliability Monitor, Device Manager, WinGet, SFC, DISM, Remote Desktop |

This VM was kept separate from my previous Active Directory lab.

## Hands-on Skills Demonstrated

| Area | What I did | Evidence |
| --- | --- | --- |
| System diagnostics | Investigated CPU, memory, applications, and startup performance | [Task Manager](./01-task-manager-baseline.png) · [Startup apps](./07-startup-onedrive-disabled.png) |
| Print troubleshooting | Stopped and restored the Print Spooler service, then verified printing to PDF | [Service recovery](./12-print-spooler-recovery.png) · [PDF test](./13-pdf-print-test.png) |
| Event analysis | Inspected Windows System events, including service error 7023 | [Event 7023](./15-event-7023-analysis.png) |
| Storage maintenance | Used Windows Storage cleanup; recovered approximately 1.2 GB of space | [Before](./16-storage-before-cleanup.png) · [After](./18-storage-after-cleanup.png) |
| Windows repair | Ran SFC and DISM checks; SFC reported no integrity violations and DISM RestoreHealth finished successfully | [SFC](./20-sfc-integrity-check.png) · [DISM](./23-dism-restorehealth.png) |
| Software deployment | Installed 7-Zip manually and Notepad++ using WinGet | [7-Zip](./03-7zip-installation.png) · [WinGet installation](./05-notepadpp-installation-and-verification.png) |
| Application recovery | Used the Calculator Repair option and confirmed the app worked afterward | [Repair](./06-calculator-repair.png) · [Functionality test](./07-calculator-functionality-test.png) |
| Software removal | Uninstalled 7-Zip and Notepad++ and verified package removal | [7-Zip removal](./10-7zip-uninstallation.png) · [Notepad++ removal](./11-notepadpp-uninstallation-and-verification.png) |
| Windows updates | Reviewed update history, installed hotfix records, and update services | [History](./03-update-history.png) · [PowerShell verification](./04-installed-patches-and-update-services.png) |
| Hardware diagnostics | Inspected network adapter driver properties and investigated a device warning | [Driver details](./02-network-driver-properties.png) · [Device warning](./06-hardware-health-base-system-device-error.png) |
| Network recovery | Simulated a disabled Ethernet adapter, diagnosed it, re-enabled it, and confirmed HTTPS connectivity | [Failure](./04-disabled-adapter-diagnosis.png) · [Recovery](./05-network-adapter-recovery.png) |
| Remote support | Enabled RDP, checked the service and port, and connected from the host through VirtualBox NAT port forwarding | [Service test](./03-rdp-service-and-port-test.png) · [Successful session](./06-successful-rdp-session.png) |
| Help Desk fundamentals | Tested DNS, cleared DNS cache, created a local test user, reset its password, and collected asset data | [DNS verification](./02-dns-flush-and-connectivity.png) · [User creation](./03-local-user-creation.png) · [Password reset](./04-local-password-reset.png) |

## Selected Troubleshooting Cases

### Case 1: Printing Service Unavailable

- **Issue simulated:** Print Spooler service stopped.
- **Investigation:** Checked the service state in Windows Services and PowerShell.
- **Action:** Restarted the Print Spooler service.
- **Verification:** Confirmed the service was running and opened a PDF created through the print workflow.
- **Evidence:** [Spooler recovered](./12-print-spooler-recovery.png) | [PDF output](./13-pdf-print-test.png)

### Case 2: Network Connectivity Lost

- **Issue simulated:** Ethernet adapter disabled inside the Windows 11 VM.
- **Investigation:** Inspected Device Manager and ran `Get-NetAdapter`.
- **Action:** Re-enabled the adapter.
- **Verification:** Adapter showed `Up`, and an HTTPS connection test on port 443 succeeded.
- **Evidence:** [Disabled state](./04-disabled-adapter-diagnosis.png) | [Connection restored](./05-network-adapter-recovery.png)

### Case 3: Application Installation and Removal

- **Task:** Install Notepad++ using Windows Package Manager.
- **Investigation:** An initial command used an incorrect package ID.
- **Action:** Corrected the package ID to `Notepad++.Notepad++` and installed the application using WinGet.
- **Verification:** Confirmed the installed package, then later uninstalled it successfully.
- **Evidence:** [Installation and verification](./05-notepadpp-installation-and-verification.png) | [Removal](./11-notepadpp-uninstallation-and-verification.png)

### Case 4: Windows System Health

- **Task:** Check Windows system files and component store health.
- **Actions:** Used `sfc /scannow`, `DISM /Online /Cleanup-Image /CheckHealth`, `/ScanHealth`, and `/RestoreHealth`.
- **Verification:** SFC reported no integrity violations; DISM completed successfully.
- **Evidence:** [SFC output](./20-sfc-integrity-check.png) | [DISM output](./23-dism-restorehealth.png)

### Case 5: Remote Desktop Assistance

- **Task:** Establish an RDP connection from the physical host to the Windows 11 VM.
- **Actions:** Enabled RDP in the guest and configured VirtualBox NAT port forwarding for a local host connection.
- **Verification:** Opened a successful Remote Desktop session through `127.0.0.1:3390`.
- **Evidence:** [RDP configuration](./05-rdp-client-configuration.png) | [Connected session](./06-successful-rdp-session.png)

## Microsoft Cloud Administration: Theory Only

I reviewed Microsoft Learn material about cloud administration concepts, but I **did not have a Microsoft 365/Entra/Intune administrator tenant** for practical cloud exercises.

- **Microsoft 365:** User account provisioning and administrative concepts. [Training screenshot](./01-microsoft-365-user-accounts-training.png)
- **Microsoft Entra ID:** Multifactor authentication concepts. [Training screenshot](./01-entra-id-mfa-training.png)
- **Microsoft Intune:** Endpoint management concepts discussed as part of the lab plan; no hands-on deployment or training screenshot is included in this repository.

These are learning activities, **not claims of hands-on Microsoft cloud administration**.

## Scope and Known Limitations

- Windows Update installation was not completed as a dedicated end-to-end exercise. I reviewed available updates, update history, installed patches, and service status. Some Windows updates were already installed or in progress during the lab.
- A **Base System Device** warning was identified in Device Manager and remained unresolved; I did not claim to fix this driver issue.
- Calculator **Repair** and functional testing are evidenced, but successful completion of a separate **Reset** operation is not verified.
- This was a simulated environment, not a production help desk or enterprise Intune deployment.

## Tools and Commands Used

`Get-NetAdapter` · `Get-PnpDevice` · `Get-Service` · `Get-HotFix` · `Get-LocalUser` · `Get-ComputerInfo` · `Get-Volume` · `ipconfig` · `nslookup` · `Test-NetConnection` · `winget` · `sfc` · `DISM`

## Evidence

This repository includes **65 selected screenshots** with numbered, descriptive filenames. Screenshots are stored in the repository root and linked directly above so that each practical result can be reviewed.

## Key Takeaways

This project strengthened my ability to follow an IT troubleshooting process: **identify a problem, inspect system evidence, perform a controlled change, verify the result, and document the outcome**. It also gave me practical experience using Windows 11 and PowerShell in realistic entry-level support scenarios.

---

*Personal learning project for Junior IT Support, Help Desk, and Desktop Support roles.*
