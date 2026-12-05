# 07 - Testing Results

## Objective

Record the outcome of every test case with evidence, so another admin can verify the lab works.

## Test environment

| Item | Value |
|------|-------|
| Date tested | `<2026-11-1-29>` |
| Device | `physical, win 11 OS home` |
| Enrollment method | `entra registered/intune enrolled` |
| Licenses | `e3` |

## Results

| ID | Test | Expected | Result | Evidence |
|----|------|----------|--------|----------|
| T1 | Enroll device | Appears in Devices > All devices | ✅ | <img width="805" height="410" alt="config succeeded" src="https://github.com/user-attachments/assets/738bf286-6d53-4121-b3ce-781b19620132" /> |
| T2 | Compliance policy applied | Compliant, or a clear failure reason | ✅ |<img width="610" height="549" alt="compliance failed" src="https://github.com/user-attachments/assets/dc91fa52-eb39-4a0f-9308-db6745f06cf0" /> <img width="592" height="498" alt="compliance passing-b4-failing" src="https://github.com/user-attachments/assets/eed3a16e-7df1-45cf-a8fd-40a537e36c91" />|
| T3 | Configuration profile applied | Setting visible, status Succeeded | ✅ |<img width="805" height="410" alt="config succeeded" src="https://github.com/user-attachments/assets/5a739c0a-36be-4920-8936-210173d32c1c" /> <img width="1083" height="499" alt="config defender scan settings 1" src="https://github.com/user-attachments/assets/46faa3a0-fc2e-43c8-9926-5702229d4dc7" />|
| T4 | Required app deployment | Installs silently | ❌ | <img width="594" height="654" alt="intune app status" src="https://github.com/user-attachments/assets/c1e6a3b2-bc8f-4918-bd80-7bbcea33f16f" /> |
| T5 | Conditional Access, compliant device | Sign-in succeeds | ✅ | <img width="1920" height="1080" alt="ca-policy-settings applied and denied" src="https://github.com/user-attachments/assets/90311e62-ab07-4955-bd5b-5169bc6b76a5" />|
| T6 | Conditional Access, non-compliant device | Sign-in blocked | ✅ | <img width="748" height="1080" alt="comply deny image" src="https://github.com/user-attachments/assets/b1c67dbc-027d-402d-805a-94d8b6ff4cc5" /> |

## Detailed notes per test

### T1 - Enrollment
- Steps taken: on the Windows 11 Home device, opened Settings > Accounts > Access work or school, selected Connect and signed in as pilot. The device is Entra registered (Join and Autopilot are not available on Home). Then checked Intune admin center > Devices > All devices.
- Observed result: the device appeared in Intune as managed, with pilot as the primary user, and synced.
- Issues: renaming and updating the PC created a second, stale Entra device record, which was deleted after matching Device IDs with dsregcmd /status. A later Windows update left the PC's Entra identity out of step with Intune's record (Company Portal said the organization had deleted the device). Fixed by retiring the device in Intune, removing the stale Entra record, disconnecting the account, restarting and reconnecting. See enrollment and the lab journal.

### T2 - Compliance
- Steps taken: created Win-Compliance-Baseline (Windows 10 and later) requiring a password, the firewall and antivirus, with the noncompliance action set to 0 days (immediate) so changes show right away. Left BitLocker, Defender Antimalware, minimum OS version and Configuration Manager compliance unconfigured. Assigned to Intune-Pilot, synced the device, then turned the Windows Firewall off to trigger non-compliance and turned it back on.
- Observed result: the device reported Compliant when all three settings were met, and Not compliant when the firewall was off. Timings: Not compliant after immediately , Compliant again after immediately (not counting synce delay).
- Issues: BitLocker was skipped because Windows 11 Home does not support full BitLocker management. With a 0-day grace period, an unevaluated device can briefly look non-compliant, so sync and wait before judging. See compliance.

### T3 - Configuration
- Steps taken: created a settings catalog profile, Win-Defender-Config, enabling "Check for signature updates before running a scan" (normally off by default, so a change is visible), and assigned it to Intune-Pilot. Recorded the starting value on the device with Get-MpPreference | Select-Object CheckForSignaturesBeforeRunningScan.
- Observed result: the value changed from False to True after the device auto-synced at 01:19, and Intune showed the profile as applied. Before and after screenshots captured.
- Issues:the first command attempt failed with "command not recognised" because I typed in Command Prompt instead of PowerShell. The optional Edge, lock screen and update ring profiles were not tested.

### T4 - App deployment
- Steps taken: assigned Company Portal as a Microsoft Store app (new), Required, System install behavior, to Intune-Pilot. Synced the device.
- Observed result: Intune showed "Agent installation failed, error code 0x0, Unknown"
- Issues: Microsoft's documentation lists Store app (new), Win32 and MSI as not supported on Windows Home. See app deployment for evidence and sources.

### T5 and T6 - Conditional Access
- Steps taken: created CA-Require-Compliant-Device in Report-only (users Intune-Pilot, admin and break-glass excluded, target Office 365, grant Require device to be marked as compliant). Signed in to office.com as pilot in Edge on the pilot device while compliant, then turned Windows Firewall off, waited for the device to report Not compliant, and signed in again.
- Observed result: the compliant device signed in successfully. After the firewall was turned off, the device was reported Not compliant and the sign-in failed the policy.
- Issues: no issues

## Defects and fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| | | |

## Summary

- Tests passed: `<6>` of 7
- Biggest surprise: the limitations of windows HOME
- What I would change: I would test this again with windows pro

