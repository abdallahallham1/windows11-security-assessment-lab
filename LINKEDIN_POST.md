# Windows 11 Security Assessment: Payload Execution, UAC & Privilege Boundary Analysis

I am documenting an ongoing practical security research project focused on Windows 11 payload execution, session analysis, UAC, and local privilege boundaries.

### Completed work
- Generated and manually executed a Windows Meterpreter Reverse HTTPS test payload on my own Windows host.
- Established a Meterpreter session using Kali Linux and Metasploit.
- Enumerated operating-system details and the current user context.
- Inspected the session token and identified a Medium Integrity level, with the Administrators group marked as deny-only.
- Reviewed UAC configuration values without changing system settings.
- Compared the Meterpreter token with a separate, user-approved elevated Command Prompt showing High Integrity.

### Ongoing research
I am continuing to study Windows UAC behavior, documented Local Privilege Escalation vulnerabilities, and the relationship between affected Windows builds and security updates. No vulnerability-based UAC bypass or privilege escalation has been demonstrated in this phase.

The goal is to understand Windows security boundaries through hands-on testing, evidence-based analysis, and accurate technical documentation.

#CyberSecurity #Windows11 #Metasploit #RedTeam #UAC #PrivilegeEscalation #SecurityResearch

Project repository: https://github.com/abdallahallham1/windows11-security-assessment-lab
