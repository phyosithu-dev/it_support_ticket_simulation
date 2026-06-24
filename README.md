# IT Support Ticket Simulation Lab

## Overview

This project demonstrates common IT Support and Service Desk troubleshooting scenarios. The objective is to simulate real-world support tickets and document the investigation, resolution, and root cause analysis process.

The scenarios are based on technologies including Active Directory, Microsoft Intune, Microsoft 365, Windows 11, Networking, DHCP, and DNS.

---

# Ticket #1 - User Account Locked Out

## Problem

User reports being unable to sign into their Windows account.

## Investigation

* Checked Active Directory Users and Computers.
* Verified account status.
* Found account locked due to multiple failed password attempts.

## Resolution

* Unlocked the account.
* Confirmed successful user login.

## Root Cause

Incorrect password entered multiple times.

---

# Ticket #2 - Password Reset Request

## Problem

User forgot their password and cannot access company resources.

## Investigation

* Verified user identity.
* Checked account status.

## Resolution

* Reset password in Active Directory.
* Forced password change at next login.

## Root Cause

Forgotten password.

---

# Ticket #3 - DNS Resolution Failure

## Problem

User could access the internet but could not access:

fileserver.company.local

## Investigation

* Ping by hostname failed.
* Ping by IP address succeeded.
* Reviewed DNS configuration.

## Resolution

* Corrected DNS server settings.

## Root Cause

Incorrect DNS server configuration.

---

# Ticket #4 - DHCP Configuration Issue

## Problem

Workstation received incorrect network configuration.

## Investigation

* Checked DHCP settings.
* Identified multiple DHCP pools configured.

## Resolution

* Removed incorrect DHCP scope.
* Renewed DHCP lease.

## Root Cause

Conflicting DHCP configurations.

---

# Ticket #5 - Intune Application Deployment Failure

## Problem

Application deployment showed no installation status.

## Investigation

* Verified device enrollment.
* Checked group assignment.
* Reviewed deployment settings.

## Resolution

* Repackaged application using MSI installer.
* Redeployed application through Microsoft Intune.

## Root Cause

Incorrect application packaging and deployment configuration.

---

# Ticket #6 - Microsoft Store Application Not Installing

## Problem

Required application was not installing on managed devices.

## Investigation

* Checked device sync status.
* Verified user assignment.
* Confirmed device enrollment status.

## Resolution

* Performed Intune device synchronization.
* Verified successful deployment.

## Root Cause

Policy synchronization delay.

---

# Ticket #7 - BitLocker Encryption Deployment

## Problem

Device encryption policy did not appear to apply.

## Investigation

* Reviewed Intune Endpoint Security policies.
* Verified policy assignment.

## Resolution

* Forced device synchronization.
* Confirmed BitLocker encryption prompt appeared.

## Root Cause

Device had not yet synchronized with Intune.

---

# Ticket #8 - Firewall Policy Verification

## Problem

Need to verify firewall policy deployment.

## Investigation

* Reviewed Endpoint Security policy status.
* Checked Windows Defender Firewall settings.

## Resolution

* Confirmed firewall profiles were enabled.
* Verified policy deployment through Intune.

## Root Cause

Verification request.

---

# Ticket #9 - User Cannot Access Shared Resource

## Problem

User unable to connect to internal file server.

## Investigation

* Tested network connectivity.
* Verified DNS resolution.
* Checked IP configuration.

## Resolution

* Corrected network settings.
* Verified successful connectivity.

## Root Cause

Incorrect network configuration.

---

# Ticket #10 - New Device Enrollment

## Problem

New company device needs to be enrolled and managed.

## Investigation

* Verified Microsoft Entra ID configuration.
* Confirmed licensing and enrollment eligibility.

## Resolution

* Joined device to Microsoft Entra ID.
* Confirmed successful Microsoft Intune enrollment.

## Root Cause

New device onboarding request.

---

## Technologies Demonstrated

* Active Directory
* Microsoft Intune
* Microsoft Entra ID
* Microsoft 365
* Windows 11
* DHCP
* DNS
* BitLocker
* Microsoft Defender
* Endpoint Security
* Device Enrollment
* Application Deployment
* Troubleshooting Methodology

---

## Skills Demonstrated

* Incident Troubleshooting
* Root Cause Analysis
* Documentation
* User Support
* Identity Management
* Endpoint Management
* Network Troubleshooting
* Microsoft 365 Administration

---

## Author

Phyo Si Thu Hein

GitHub:
https://github.com/phyosithu-dev

---

## Project Status

Completed

This project demonstrates practical troubleshooting and problem-solving skills commonly required in IT Support, Service Desk, and Desktop Support roles.
