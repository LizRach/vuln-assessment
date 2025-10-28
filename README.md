
🛡️ Vulnerability Assessment using OpenVAS

📘 Project Overview

This project demonstrates my ability to perform a full vulnerability assessment using Greenbone Vulnerability Manager (OpenVAS) — an open-source scanning tool used to identify, evaluate, and report system vulnerabilities.
The goal was to scan a Windows host within a controlled lab environment, analyze detected weaknesses, and export the final report for documentation.

🧩 Tools & Technologies

Operating System: Kali Linux

Scanner: Greenbone Vulnerability Manager (OpenVAS)

Network Mapper: Nmap

Database: PostgreSQL

Report Format: PDF

⚙️ Configuration & Setup Steps

Installed and initialized GVM services
Ensured all components (gvmd, gsad, ospd-openvas) were active and synchronized.
Verified setup using:

sudo gvm-check-setup


Validated the scanner and socket connection
Confirmed the scanner was active and properly linked:

sudo runuser -u _gvm -- gvmd --verify-scanner=08b69003-5fc2-4037-a479-93b440211c73


Created a new scan target (WindowsHost)
Added the target IP manually via the GVM web interface.

Created a new task using “Full and Fast” scan configuration
Selected:

Scanner: OpenVAS Default

Order for target hosts: Sequential

Max concurrently scanned hosts: 20

Launched and monitored the scan
The scan was successfully initiated after ensuring the scanner was linked and responding.

Exported the final vulnerability report
Exported in PDF format for analysis and documentation.


🖼️ Screenshots
Screenshot	Description

	Greenbone web dashboard showing system overview

	Terminal view of initial Nmap scan

	Target setup for Windows host

	Task created and configured for scan

	Active scan progress in GVM interface
📄 Report

You can view or download the final vulnerability report here:
📑 Windows Scan Report (PDF)

🧠 Summary of Results

The WindowsHost system was successfully scanned using the Full and Fast configuration.

Vulnerabilities were detected and categorized based on severity levels (High, Medium, Low).

Recommendations were generated automatically by OpenVAS for remediation.

The exported report provides a detailed list of vulnerabilities with CVE references.

🧰 Skills Demonstrated

Vulnerability scanning and management

Network and host configuration analysis

Report generation and interpretation

Security assessment workflow documentation
