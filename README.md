# SCAP 4.67.0 Download for Windows (x64)

![version](https://img.shields.io/badge/version-4.67.0-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-checksums%20only-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

SCAP is the CIS-CAT Pro Assessor: a command-line scanner that evaluates a Windows machine against CIS Benchmarks and SCAP content and writes a compliance report.

<p align="center">
  <a href="https://www.cisecurity.org/cybersecurity-tools/cis-cat-pro" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-SCAP_4.67.0_%C2%B7_SHA256SUMS-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download SCAP">
  </a>
</p>

| | |
|---|---|
| **Version** | 4.67.0 |
| **OS** | Windows 11, Windows 10, Windows Server 2016 and newer (x64) |
| **License** | Free (CIS-CAT Lite); Pro requires CIS SecureSuite membership |
| **Size** | Delivered from CIS WorkBench (no public package) |
| **SHA-256** | Published with the release assets |

## Key Features

The Assessor reads a benchmark, turns it into a set of checks, runs those checks against the local machine and writes a report. Checks cover registry settings, security policy, service state, audit configuration and file permissions — the same items an auditor asks about.

Two content families are supported: CIS Benchmarks, which are CIS's own hardening guides, and SCAP content in OVAL and XCCDF form, which is what US federal assessments use. The same scanner can produce either report, and the profile decides which checks apply.

Reports come out as HTML for reading and CSV for tracking. The HTML report groups results by profile and shows pass, fail and not-applicable per rule, with the expected and actual value for each failure. That last column is what makes the report useful: it says what to change, not just that something failed.

The command line is the normal way to run it: `Assessor-CLI.bat` with a benchmark, a profile and an output folder. The exit code reflects whether the scan completed, not whether the machine passed, so a failing machine is a successful scan.

The free edition is enough for a single workstation and a handful of checks. It ships with a reduced benchmark set and no automation hooks. The paid edition adds the full library, remote assessment and scheduling, which is what a fleet needs; the scanner itself is the same binary in both cases.

The report is evidence, not a fix. It lists what differs from the benchmark and by how much, and every change still needs a maintenance window and a rollback plan; treating the HTML as a to-do list is how compliance work breaks a desktop.

## Works with

| | |
|---|---|
| **Operating system** | Windows 11, Windows 10, Windows Server 2016, 2019, 2022 |
| **Runtime** | Bundled Java runtime; no separate JRE installation |
| **Content** | CIS Benchmarks, SCAP 1.2/1.3 content in OVAL and XCCDF |
| **Editions** | CIS-CAT Lite (free) and CIS-CAT Pro (SecureSuite membership) |
| **Output** | HTML report, CSV export, console output |
| **Automation** | `Assessor-CLI.bat` with benchmark, profile and output path |
| **Rights** | Local administrator for checks that read security policy |
| **Network** | Only for downloading benchmark content and licence validation |

## Install

1. Sign in to CIS WorkBench, open the CIS-CAT Pro Assessor download page and take the Windows package.
2. Unpack the archive to a folder without spaces in the path; the CLI scripts break on paths with spaces in some versions.
3. Open a command prompt as administrator in the `Assessor` folder.
4. Run `Assessor-CLI.bat -b benchmarks\CIS_Microsoft_Windows_11_Enterprise_Benchmark_v3.0.0-xccdf.xml -p 'Level 1 (L1) - Corporate/Enterprise Environment' -r reports\win11.html`.
5. Open the HTML report and read the failures column first. A clean pass on a default Windows install usually means the wrong profile was selected.
6. Keep the CSV next to the HTML. The HTML is for reading, the CSV is for comparing runs; a second scan that differs only in three rows is easier to review as a diff than as two reports.

## Silent install

```cmd
powershell -NoProfile -Command "Expand-Archive -Path .\CIS-CAT-Pro-Assessor.zip -DestinationPath C:\Tools\CIS-CAT -Force"
```

There is no MSI: the assessor is a folder with a bundled runtime and batch files. Deployment is an unzip plus a scheduled task that calls `Assessor-CLI.bat` with the profile and output path. Licence activation for the Pro edition is a separate step and needs outbound access.

## Verify the download

The package comes from CIS WorkBench, and the release assets here carry the SHA-256 of the archive that was tested. Compare before unpacking; a truncated zip fails halfway through extraction and leaves a folder that looks complete but cannot run a scan.

```powershell
Get-FileHash .\installer.exe -Algorithm SHA256
```

## Troubleshooting

**Assessor-CLI.bat exits immediately.** The path contains spaces or the bundled Java runtime was blocked by antivirus. Move the folder to `C:\Tools\CIS-CAT` and rerun.

**Report says not applicable for every rule.** The profile does not match the OS version. Pick the benchmark that matches the build, not the newest one available.

**Scan fails on security policy checks.** The prompt is not elevated. Policy and audit checks need local administrator rights.

**Pro edition reports a licence error.** The SecureSuite licence was not activated, or the machine cannot reach the validation endpoint. Activate before scheduling scans.

## FAQ

**Is CIS-CAT Lite free?**

Yes, with a smaller benchmark set and no automation features. The Pro edition requires CIS SecureSuite membership.

**Does it change the machine?**

No. The assessor only reads configuration; remediation is a separate manual or scripted step.

**Can it scan a remote machine?**

The Pro edition supports remote assessment. The Lite edition scans the local machine.

**How is it different from the NIWC SCC tool?**

SCC focuses on DISA STIG content; CIS-CAT focuses on CIS Benchmarks and SCAP content. Many organisations run both.

Unpack the assessor, open an elevated prompt, and run the benchmark that matches the build before reading a single failure.
