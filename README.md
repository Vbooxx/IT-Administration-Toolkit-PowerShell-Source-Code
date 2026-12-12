IT Administration Toolkit – PowerShell

A PowerShell-based Windows administration toolkit designed to automate basic system and network diagnostics.

This project demonstrates how IT professionals can use PowerShell scripting to collect system information, troubleshoot common network issues, and generate automated diagnostic reports.

Project Overview

The IT Administration Toolkit uses built-in PowerShell commands to gather important Windows system and network information. Instead of manually checking each setting, the script automates the process and saves the collected results into a timestamped text report.

This project was developed as a practical demonstration of Windows system administration, network troubleshooting, and IT automation.

Features

Operating System Information: Retrieves Windows operating system details, version, build number, and last boot time.

Network Configuration: Displays network interfaces, IPv4 addresses, and default gateways.

Connectivity Testing: Tests network connectivity using an external IP address.

DNS Resolution: Verifies DNS functionality by resolving a domain name.

Automated Reporting: Collects diagnostic results and saves them into a timestamped text file.

Technologies Used

PowerShell 5.1

Windows 11

Windows Management Instrumentation (WMI/CIM)

Windows Networking Cmdlets

PowerShell Commands Demonstrated

Command

Purpose

Get-CimInstance

Retrieves Windows operating system information.

Get-NetIPConfiguration

Displays network configuration details.

Test-Connection

Tests connectivity to an external IP address.

Resolve-DnsName

Performs DNS resolution checks.

Out-File

Saves diagnostic information into a text report.

Requirements

Windows 10 or Windows 11

Windows PowerShell 5.1 or newer

Network connection for external connectivity and DNS testing

No additional software or PowerShell modules required

Installation and Usage

Download or clone this repository.

Locate the IT-Administration-Toolkit.ps1 file.

Open Windows PowerShell.

Navigate to the directory containing the script.

Execute the following command:

.\IT-Administration-Toolkit.ps1

Allow the script to complete its diagnostic checks.

Locate the generated diagnostic report on your Desktop.

Generated Report

After execution, the toolkit creates a timestamped text file containing the collected diagnostic information.

The report includes:

Operating system information

Network interface configuration

Internet connectivity test results

DNS resolution results

Diagnostic completion information

Skills Demonstrated

PowerShell scripting, Windows system administration, network troubleshooting, system diagnostics, IT automation, command-line administration, technical documentation, and problem-solving.

Project Purpose

The purpose of this project is to demonstrate how scripting can simplify routine IT administrative tasks. Automating common diagnostic procedures can reduce repetitive manual work, improve troubleshooting efficiency, and provide consistent documentation of system conditions.

This project represents a practical application of skills developed through Information Technology coursework and independent technical learning.

Author

Mark Knott

Information Technology – Networking, Systems Management, and Programming

Project: IT Administration Toolkit – PowerShell
