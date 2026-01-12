## Cloud SIEM & SOC Operations Project - Microsoft Sentinel + Defender XDR.

As organizations move deeper into the cloud, security visibility, detection, and response must evolve beyond traditional tools.
To strengthen my cloud security and SOC skillset, I designed and implemented an end-to-end SIEM and security operations workflow using Microsoft Sentinel and Microsoft Defender XDR.
This project simulates a real enterprise environment where the security team needs centralized logging, real-time threat detection, automation, and unified incident management across Azure and endpoints.

## The organization faced the following challenges:
- No centralized SIEM for Azure and Windows workloads
- Limited visibility into Azure resource activity
- Risk of privilege escalation on Windows virtual machines
- Manual incident handling with no automation
- Disconnected SIEM and XDR tooling
  
## The goal was to build a cloud-native SOC solution that:
- Collects and retains security logs for investigations
- Detects suspicious activity in near real time
- Automates incident ownership
- Integrates SIEM with XDR for unified operations
- Follows the principle of least privilege
  
## Tools Used:
- Microsoft Sentinel
- Azure Log Analytics Workspace
- Azure Activity Logs
- Windows Security Events via AMA
- Microsoft Defender for Cloud
- Microsoft Defender XDR
- KQL (Kusto Query Language)
- Sentinel Analytics & Automation Rules
- Copilot
  
## Design Decisions:
- Logs stored in East and West US for 180-day log retention for compliance and investigations.
- Targeted data collection to reduce noise and cost.
  
## Implementation:

## 1️⃣ SIEM Deployment & Governance
- Created Log Analytics Workspaces in the West and East US region
- Onboarded Microsoft Sentinel to the workspaces
- Configured 180 days of log retention
- Assigned Microsoft Sentinel Contributor role to a SOC operator.

## 2️⃣ Log Ingestion via Content Hub
Deployed and configured Microsoft Sentinel Content Hub solutions for windows Security Events, azure activity, Microsoft Defender for Cloud, Microsoft Entra ID etc.
## Key configurations:
- Azure Activity logs applied to all existing and future resources
- Defender for Cloud connected with bi-directional sync only
- Azure Activity workbook added to My Workbooks for visibility
- Microsoft Entra ID to collect logs like Sign-In , Audit logs etc.

## 3️⃣ Windows VM Security Monitoring (AMA + DCR)
- Configured Windows Security Events via Azure Monitor Agent (AMA)
- Created a Data Collection Rule (DCR) targeting windows VM
- Collected all Windows security events from the windows VM.

## 4️⃣ Threat Detection & Analytics Rules:
- Enabled detection for suspicious cloud activity
- Created an analytic rule to find suspicious number of resource creation or deployment activities, runs every hour and queries data from the previous 1 hour.

## 5️⃣ Near Real-Time (NRT) Privilege Escalation Detection for fast detection and response:
- Created an NRT analytic rule using KQL to detect when a user is added to the local Administrators group, mapped to Privilege Escalation MITRE tactic
This helps detect: Potential compromised identities, unauthorized Azure resource creation and abnormal deployment behavior.

## 6️⃣ SOC Automation & Incident Ownership
- Built an Automation Rule that triggers on incidents created by the NRT rule and automatically assigns incident.

## 7️⃣ Attack Simulation & Validation
To validate the entire detection pipeline, I performed a simulated privilege escalation attack on the windows VM: I created a local user and added the user to the Administrators group

## Results:
- Sentinel generated an incident
- Correct severity and tactics were applied
- Incident was automatically assigned.

## 8️⃣ Unified SIEM & XDR Integration
- Installed Microsoft Defender XDR Content Hub solution
- Connected Microsoft Sentinel to Defender XDR
- Enabled unified incident and alert streaming
- Performed Advanced Hunting using Sentinel tables inside Defender XDR

## Project Outcomes
✅ Cloud-native SIEM deployment
✅ Centralized Azure & endpoint logging
✅ KQL-based analytics & NRT detection
✅ Privilege escalation detection & validation
✅ SOC automation and incident ownership
✅ Microsoft Sentinel + Defender XDR integration
✅ Real-world SOC workflows and attack simulation
