# Windows 11 Security Assessment & Privilege Escalation Research

**Author:** Abdullah Al Lahham  
**Date:** 28 December 2026  
**Status:** Initial access and token analysis completed; LPE research ongoing.

## Project Overview

This project documents an authorized self-assessment of the author's own Windows host using Kali Linux, MSFVenom, and Metasploit. The work covers payload execution, a reverse HTTPS Meterpreter session, system and user enumeration, UAC configuration review, and integrity-level analysis.

## Full Technical Report

- [Download the technical report (PDF)](REPORT.pdf) — recommended reading version.
- [Open the editable report (DOCX)](REPORT.docx).
- [View the LinkedIn post draft](LINKEDIN_POST.md).

## Repository Structure

```text
windows11-security-assessment-lab/
├── README.md
├── REPORT.pdf
├── REPORT.docx
├── LINKEDIN_POST.md
└── evidence/
    ├── 01_kali_interface_payload_list.png
    ├── 02_payload_generation.png
    ├── 03_handler_meterpreter_sysinfo.png
    ├── 04_keyscan_test.png
    ├── 05_medium_integrity_token.png
    ├── 06_uac_configuration.png
    ├── 07_windows_build.png
    └── 08_high_integrity_cmd.png
```

## Verified Results

- A Windows Meterpreter Reverse HTTPS payload was generated and manually executed by the author.
- A Meterpreter session was established successfully.
- The target reported a 64-bit Windows 11-family OS; the Meterpreter process was x86/windows.
- The session ran as the local ASUS account with a Medium Integrity token.
- The Administrators group appeared as `Group used for deny only` in the Meterpreter token.
- A separate Command Prompt launched with user-approved UAC elevation showed Administrators enabled and High Mandatory Level.
- UAC registry values were recorded without modifying them.
- A controlled keyscan feature test was documented; captured text is redacted in public evidence.

## Important Limitations

- The payload was manually executed on the author's own host; no Windows vulnerability was used to obtain initial access.
- The separate high-integrity Command Prompt is not the Meterpreter session.
- No UAC bypass, vulnerability-based Administrator escalation, or SYSTEM access is claimed.
- CVE compatibility and patch applicability research remains ongoing. Do not infer that all unpatched Windows 11 systems are vulnerable.

## Environment

- Attacker: Kali Linux running in VMware Workstation
- Target: Author-controlled physical Windows host
- Framework: Metasploit Framework 6.4.135-dev (as displayed in evidence)
- Payload family: `windows/meterpreter/reverse_https`
- Handler port: TCP/443
- Reported OS build: `26300.10253` (DisplayVersion `26H2`)

The registry query returned `ProductName: Windows 10 Home` and `EditionID: Core`, while Meterpreter reported Windows 11 and the registry displayed `26H2`. This discrepancy is retained in the report and should be independently confirmed using Windows Settings or `winver`.

## Repository Structure

```text
REPORT.pdf
REPORT.docx
README.md
LINKEDIN_POST.md
evidence/
  01_kali_interface_payload_list.png
  02_payload_generation.png
  03_handler_meterpreter_sysinfo.png
  04_keyscan_test.png
  05_medium_integrity_token.png
  06_uac_configuration.png
  07_windows_build.png
  08_high_integrity_cmd.png
```

## References

- [Microsoft: How User Account Control works](https://learn.microsoft.com/en-us/windows/security/identity-protection/user-account-control/how-user-account-control-works)
- [Microsoft: Mandatory Integrity Control](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control)
- [Metasploit: How payloads work](https://docs.metasploit.com/docs/using-metasploit/basics/how-payloads-work.html)
- [Metasploit: HTTP communication](https://docs.metasploit.com/docs/using-metasploit/advanced/meterpreter/meterpreter-http-communication.html)
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide)
- [NIST NVD](https://nvd.nist.gov/)
- [CISA KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

> All tests were conducted on a system controlled by the author. Do not run payloads or testing tools against systems without explicit authorization.
>
> ---

## Evidence & Screenshots

### 1. Kali Linux and Payload Preparation
![Kali Interface](evidence/01_kali_interface_payload_list.png)

### 2. Payload Generation
![Payload Generation](evidence/02_payload_generation.png)

### 3. Meterpreter Session and System Information
![Meterpreter Session](evidence/03_handler_meterpreter_sysinfo.png)

### 4. Controlled Keyscan Test
![Keyscan Test](evidence/04_keyscan_test.png)

### 5. Medium Integrity Token Analysis
![Medium Integrity](evidence/05_medium_integrity_token.png)

### 6. UAC Configuration
![UAC Configuration](evidence/06_uac_configuration.png)

### 7. Windows Build Verification
![Windows Build](evidence/07_windows_build.png)

### 8. High Integrity Administrator Context
![High Integrity](evidence/08_high_integrity_cmd.png)

---

## Research Status

Initial access and UAC analysis completed.
Local Privilege Escalation research remains ongoing.

**Note:** The High Integrity context was obtained through a separate, user-approved UAC elevation. No successful UAC bypass or exploitation-based privilege escalation is claimed.
