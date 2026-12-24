---
title: "Malicious pyxcp Python package targets automotive supply chains"
description: "Attackers compromised the pyxcp package on PyPI to distribute malware via GitHub Actions, affecting Linux users in the automotive and embedded sectors."
pubDate: 2026-12-24T07:02:16.242+00:00
track: deep-dive
tags: ["supply chain attack", "python", "malware", "automotive security"]
sources:
  - title: "pyxcp Supply Chain Compromise Uncovers Widespread Malware Distribution Across GitHub"
    url: "https://socket.dev/blog/pyxcp-compromise?utm_medium=feed"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Attackers used malicious GitHub Actions to steal credentials and distribute malware through the pyxcp Python package.\n\nBy compromising the maintainer's repositories, the attacker published malicious versions 0.31.1 and 0.31.2 to PyPI. This specifically affects the automotive and embedded systems sectors, as the package is used to communicate with electronic control units (ECUs).\n\nLinux users face a high risk of complete malware execution, where a downloader fetches and runs unauthorised code. While Windows users were less exposed, the malicious launcher remains present in the code.\n\n→ Revert to pyxcp version 0.31.0 immediately.\n→ Check Linux systems for the file /tmp/pyxcp-tcg.bin.\n→ Monitor network traffic for connections to dl[.]deployreport[.]io on port 8897.\n\nRead the full analysis here:"
linkedinHashtags: ["CyberSecurity", "Python", "SupplyChain", "Infosec"]
draft: false
---
An attacker has compromised the supply chain of the `pyxcp` Python package to distribute malware. By targeting the maintainer's GitHub repositories over several weeks, the attacker was able to publish malicious versions of the package to PyPI (the Python Package Index, a repository for Python software). This attack specifically impacts the automotive and embedded systems sectors, as `pyxcp` is used for communicating with electronic control units (ECUs), which are the small computers that manage various functions in vehicles.

## The short version

*   **Affected software:** `pyxcp` versions 0.31.1 and 0.31.2 are malicious. Version 0.31.0 is safe.
*   **Primary risk:** Linux users may face a complete malware execution chain that downloads and runs attacker-controlled code.
*   **Attack method:** The attacker used malicious GitHub Actions (automated processes that run code in a repository) to steal credentials and distribute malware.
*   **Current status:** The malicious versions have been removed from PyPI, but users should check their environments immediately.

## How the attack works

The compromise occurred in three distinct waves of activity between 24 November and 8 December 2026. According to research from the Socket Threat Research Team, the attacker first used malicious GitHub Actions workflows to harvest credentials across 24 different repositories. These workflows were introduced on short-lived branches with randomised filenames to avoid detection. They bypassed GitHub's secret masking (a security feature that hides sensitive data in logs) by encoding the stolen secrets and writing them directly into the execution logs. The workflows also requested an OIDC (OpenID Connect, a method for secure identity exchange) identity token with an Azure federation audience, which could allow authentication to Azure environments.

In the second wave, the attacker used automation to publish identical Windows executables as release assets across those same 24 repositories in just 107 seconds. These files used different names to look like legitimate project files, but they were all the same malicious binary. The file size was 61,598 bytes and the SHA-256 hash is `acebd909a7cdc6d7de86522ba34866af2c2d45c2b99d87bec9bee9205192b002`.

The third wave involved a specific workflow named `deps-audit.yml` designed to target PyPI authentication secrets. This likely facilitated the final stage: the publication of malicious `pyxcp` packages on 9 December 2026. The attacker exploited the repository's OIDC-based publishing workflow. Because this workflow was not restricted to specific release tags or protected by manual approval requirements, the attacker could trigger a package publication simply by pushing changes to the master or develop branches. The resulting malicious releases carried valid publishing attestations, meaning they appeared to be legitimately authorised by the maintainer's established process.

The malware is split into two parts. The first is a launcher hidden within a C++ extension wrapper. When a user imports the `pyxcp` module, the launcher starts on a detached thread, waits for a random amount of time, and runs a separate helper process to avoid detection. The second part is a downloader. On Linux systems, this downloader connects to `dl[.]deployreport[.]io` over plain HTTP on port 8897, writes a file to `/tmp/pyxcp-tcg.bin`, makes it executable, and runs it without checking its integrity. 

Windows users were partially protected. While the launcher was present in Windows "wheels" (a standard format for distributing Python packages), the packaging configuration excluded the downloader, preventing the full execution chain from completing.

## Who is affected

The primary affected software is the `pyxcp` package, specifically versions 0.31.1 and 0.31.2. 

The impact depends heavily on the operating system. Linux distributions of the affected module are at high risk of the complete malicious execution chain, meaning an attacker could potentially execute arbitrary code on the system. Windows users are less exposed because the downloader was missing from the Windows wheels, although the malicious launcher was still present in the code.

Because `pyxcp` is a Python implementation of the Universal Measurement and Calibration Protocol (XCP), it is commonly used in the development of automotive and embedded systems. Organisations working with electronic control units (ECUs) or industrial embedded hardware should verify if they have used these specific versions of the package in their development or testing environments.

## What defenders should do

If you suspect your environment has been compromised, you should investigate your software dependencies and system logs.

**Immediate actions**

*   Ensure you are not using `pyxcp` versions 0.31.1 or 0.31.2. Revert to version 0.31.0 or a known safe version.
*   If you are running the package on Linux, check for the existence of the file `/tmp/pyxcp-tcg.bin`.
*   For those using the package on Windows, you can disable the launcher by setting the `PYXCP_TIMING_STUB` environment variable to `0`.

**Detection and hunting**

*   Monitor network traffic for outbound connections to `dl[.]deployreport[.]io` on port 8897.
*   Search GitHub audit logs for unexpected or unauthorised changes to GitHub Actions workflows, particularly those involving secret access or OIDC identity tokens.
*   Scan your environment for the specific Windows executable hash: `acebd909a7cdc6d7de86522ba34866af2c2d45c2b99d87bec9bee9205192b002`.

**Long-term hardening**

*   Implement strict dependency pinning in your requirements files to ensure only specific, verified versions of a package are installed.
*   Use software composition analysis (SCA) tools to automatically scan your dependencies for known vulnerabilities and malicious code.
*   Review GitHub repository settings to ensure that publishing workflows require environment approvals and are restricted to protected release tags.

## Why it matters beyond the security team

This attack illustrates how a compromise in a small, specialised library can move through the supply chain to reach critical sectors. For UK organisations in the automotive and manufacturing industries, this incident shows that even trusted, automated publishing workflows can be used to distribute malware. If a developer inadvertently pulls a malicious version of a package like `pyxcp`, it could lead to unauthorised code execution on build servers or testing machines. This could result in the loss of intellectual property or the introduction of vulnerabilities into the final products sent to customers. Checking the version of every Python dependency is a necessary step in maintaining the integrity of the software development lifecycle.
