# Windows 11 Security Assessment & Privilege Escalation Research

**Author:** Abdullah Al Lahham  
**Research status:** Initial access and token analysis completed; vulnerability-based privilege escalation research ongoing.

## Project Overview

This project documents an authorized self-assessment of the author's own Windows computer using Kali Linux, MSFVenom, and Metasploit. The practical work covers payload generation and manual execution, a reverse HTTPS Meterpreter session, system and user enumeration, UAC configuration review, and Windows integrity-level analysis.

**Important scope statement:** The payload was manually executed by the author on their own computer. No Windows vulnerability was used to obtain initial access.

## Full Technical Report

- [Download the technical report (PDF)](REPORT.pdf) — recommended version for reading and sharing.
- [Open the editable report (DOCX)](REPORT.docx).
- [Read the LinkedIn post draft](LINKEDIN_POST.md).

## Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux running in VMware Workstation |
| Target | Author-controlled physical Windows computer |
| Framework | Metasploit Framework 6.4.135-dev (as shown in the evidence) |
| Payload family | `windows/meterpreter/reverse_https` |
| Handler port | TCP/443 |
| Reported OS | Windows 11 according to Meterpreter system information |
| Build information | DisplayVersion `26H2`, build `26300.10253` from the registry query |
| Process architecture | Meterpreter reported `x86/windows` on an x64 operating system |

**Build-identification note:** The registry query returned `ProductName: Windows 10 Home` and `EditionID: Core`, while Meterpreter reported Windows 11 and the registry returned DisplayVersion `26H2` with build `26300.10253`. This metadata discrepancy is documented rather than silently resolved. The exact product branding should be corroborated with Windows Settings or `winver` before making build-specific vulnerability claims.

## Verified Results

- Generated a Windows Meterpreter Reverse HTTPS test payload using MSFVenom.
- Manually executed the payload on the author's own Windows computer.
- Successfully established a reverse HTTPS Meterpreter session.
- Enumerated system information and the current user context.
- Identified the session as running under the local `ASUS` account with a Medium Integrity token.
- Observed the local Administrators group as `Group used for deny only` in the Meterpreter token.
- Reviewed UAC registry configuration values without changing them.
- Opened a separate Command Prompt through user-approved UAC elevation and verified that it had an enabled Administrators group and High Mandatory Level.
- Performed a controlled keyscan feature test using synthetic test input; captured text is redacted in the public evidence.

## Key Technical Distinction

The High Integrity Command Prompt shown in the evidence is a **separate process** launched after the user approved the standard Windows UAC prompt. It is not the Meterpreter session and does not demonstrate a UAC bypass.

The Meterpreter session remained at Medium Integrity during the documented test.

## Research Limitations & Current Status

- No UAC bypass has been successfully demonstrated.
- No vulnerability-based Administrator privilege escalation has been demonstrated.
- No SYSTEM-level access is claimed.
- CVE compatibility and Windows patch-level research remains ongoing.
- The findings must not be generalized to all Windows 11 installations or all unpatched systems; vulnerability exposure depends on the specific affected build, configuration, and prerequisites.

## Evidence & Screenshots

The eight redacted screenshots are stored in the `evidence/` directory. Expand each item to view the corresponding evidence.

<details>
<summary><strong>1. Kali interface and payload preparation</strong></summary>

![Kali interface and payload preparation](evidence/01_kali_interface_payload_list.png)
</details>

<details>
<summary><strong>2. Payload generation</strong></summary>

![Payload generation](evidence/02_payload_generation.png)
</details>

<details>
<summary><strong>3. Handler, Meterpreter session, and system information</strong></summary>

![Meterpreter session and system information](evidence/03_handler_meterpreter_sysinfo.png)
</details>

<details>
<summary><strong>4. Controlled keyscan feature test</strong></summary>

![Redacted keyscan test](evidence/04_keyscan_test.png)
</details>

<details>
<summary><strong>5. Medium Integrity token analysis</strong></summary>

![Medium Integrity token](evidence/05_medium_integrity_token.png)
</details>

<details>
<summary><strong>6. UAC configuration</strong></summary>

![UAC configuration](evidence/06_uac_configuration.png)
</details>

<details>
<summary><strong>7. Windows build information</strong></summary>

![Windows build information](evidence/07_windows_build.png)
</details>

<details>
<summary><strong>8. Separate High Integrity Command Prompt</strong></summary>

![Separate High Integrity Command Prompt](evidence/08_high_integrity_cmd.png)
</details>

## Repository Structure

```text
windows11-security-assessment-lab/
├── README.md
├── REPORT.pdf
├── REPORT.docx
├── LINKEDIN_POST.md
├── GITHUB_UPLOAD.md
├── EVIDENCE_NOTE.txt
└── evidence/
    ├── README.md
    ├── 01_kali_interface_payload_list.png
    ├── 02_payload_generation.png
    ├── 03_handler_meterpreter_sysinfo.png
    ├── 04_keyscan_test.png
    ├── 05_medium_integrity_token.png
    ├── 06_uac_configuration.png
    ├── 07_windows_build.png
    └── 08_high_integrity_cmd.png
```

## References

- [Microsoft Learn — How User Account Control works](https://learn.microsoft.com/en-us/windows/security/identity-protection/user-account-control/how-user-account-control-works)
- [Microsoft Learn — Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)
- [Metasploit Documentation — How payloads work](https://docs.metasploit.com/docs/using-metasploit/basics/how-payloads-work.html)
- [Metasploit Documentation — Meterpreter HTTP communication](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-http-communication.html)
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide)
- [NIST National Vulnerability Database](https://nvd.nist.gov/)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

## Ethical Scope

All testing documented here was performed on a computer controlled by the author. Do not run payloads or security-testing tools against systems without explicit authorization.

