---
title: "Critical Microsoft IIS flaw allows unauthenticated code execution"
description: "A new vulnerability in Microsoft IIS and ASP.NET is being actively exploited to run remote commands on servers, including Exchange and Citrix portals."
pubDate: 2026-12-10T07:01:26.861+00:00
track: deep-dive
tags: ["microsoft", "vulnerabilities", "remote code execution", "web servers"]
sources:
  - title: "NemesIIS flaw exposes Microsoft IIS servers to zero-click attacks"
    url: "https://www.bleepingcomputer.com/news/security/nemesiis-flaw-exposes-microsoft-iis-servers-to-zero-click-attacks/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Attackers are using a new Microsoft IIS vulnerability to run commands on servers without needing a username or password.\n\nThe NemesIIS flaw affects the ASP.NET framework and is being actively exploited to deliver remote access trojans. Because the issue sits within the underlying platform rather than a single application, it exposes common services like Microsoft Exchange, Citrix portals, and Remote Desktop Web Access.\n\nFor IT teams, this means a successful exploit can grant high-level access, potentially leading to full system compromise. Rapid patching is necessary to protect internet-facing Windows servers.\n\n→ Install Microsoft December security updates and reboot systems immediately.\n→ Prioritise all internet-facing servers to reduce the risk of compromise.\n→ Monitor for suspicious activity, such as the unexpected starting of vbc.exe.\n\nRead the full technical breakdown here:"
linkedinHashtags: ["CyberSecurity", "Microsoft", "InfoSec", "PatchManagement"]
draft: false
---
A critical vulnerability in Microsoft's Internet Information Services (IIS) web server and ASP.NET framework is being actively exploited. Known as NemesIIS (CVE-2026-142748), the flaw allows unauthenticated attackers to execute code on a server without needing a username or password. Because the vulnerability exists within the underlying platform rather than a specific application, it exposes a wide range of common corporate services. Security teams should expect rapid, widespread exploitation attempts as technical details and proof-of-concept code become more available.

## The short version

*   A critical remote code execution flaw in Microsoft IIS and ASP.NET allows attackers to run commands on your servers without authentication.
*   Exploitation began on 8 December, shortly after technical details and a limited proof-of-concept were published.
*   The flaw affects many common services, including Exchange email, RD Web Access, and Citrix remote access portals.
*   Prioritise patching all internet-facing Windows servers immediately to reduce the risk of compromise.

## How the attack works

NemesIIS is a pre-authentication, remote code execution (RCE) vulnerability. RCE is a type of flaw that allows an attacker to run their own commands or software on a target machine from a remote location. The vulnerability is located in ASP.NET Web Forms, which is a web app platform that lets developers build dynamic web pages via reusable visual controls and server-side code.

Unlike many security flaws that rely on memory corruption (an error where a program accidentally overwrites its own memory), NemesIIS is entirely logic-based. An attacker sends a specially crafted HTTP request—the standard language of the web—to an application running on the .NET Framework. If the application allows runtime compilation (the ability for a program to compile code while it is running), the attacker can trigger the flaw.

When the request reaches the compiler, it forces the IIS worker process to start vbc.exe (the Microsoft Visual Basic compiler) twice. This allows the attacker to execute code with the same permissions as the application. The level of access depends on the service being targeted. On an Exchange server, this can grant the attacker SYSTEM privileges, which is the highest level of access on a Windows machine. On other services like Windows Server Update Services (WSUS), the attacker might gain Network Service permissions. On other targets, they may gain IIS application pool identities.

The vulnerability is being weaponised using various methods. Blackpoint observed attackers using the flaw to deliver a Windows variant of the TDGate remote access trojan (malicious software that provides an attacker with remote control over a computer). Researchers at Huntress noted that after gaining access, attackers ran discovery commands such as `whoami`, `hostname`, `ipconfig`, `tasklist`, `netstat -ano`, `net user`, and `route print` to understand the environment.

While a proof-of-concept (PoC) exists, it is not universally applicable to every server. The PoC requires a predictable existing page and the specific directory depth of the target application, which may not be possible for all vulnerable applications.

## Who is affected

The flaw affects all current versions of Windows Server, including instances dating back to Windows Server 2012. It specifically impacts .NET Framework 3.5 and versions 4.6.2 through 4.8.1. These versions are used on Windows 10, Windows 11, and Windows Server 2016 through 2025.

Many organisations will be exposed through the following services:
*   Microsoft Exchange email (including Outlook Web App).
*   Remote Desktop (RD) Web Access.
*   Citrix remote access portals (such as Citrix StoreFront).
*   Windows Server Update Services (WSUS).
*   Symantec Enterprise Vault.

Microsoft has warned that third-party frameworks using the same compilation mechanism are also exposed. However, ASP.NET Core and .NET 5 or later versions are not affected.

## What defenders should do

Security teams should take action in the following order:

**Immediate patching and mitigation**
*   Install the Microsoft December Patch Tuesday security updates immediately. These updates cover the affected .NET Framework versions and require a system reboot.
*   Prioritise patching all internet-facing servers as a matter of urgency. Kevin Beaumont recommends doing this within a day of the patch release.
*   If you cannot immediately upgrade an ASP.NET application, Microsoft suggests using Azure Web Application Firewall (WAF) rules to help protect the service.
*   Searchlight Labs suggests using edge rules from providers like Cloudflare or Akamai to block exploitation attempts at the network boundary.

**Detection and hunting**
*   Monitor for suspicious activity, such as the unexpected starting of vbc.exe.
*   Use Endpoint Detection and Response (EDR) tools to look for signals like web shells (malicious scripts used to maintain access) or suspicious DLL loads (the loading of external code libraries). 
*   Kevin Beaumont has published hunting queries specifically for Microsoft Defender for Endpoint to assist with this.

## Why it matters beyond the security team

The NemesIIS vulnerability presents a significant operational risk. Because it can grant high-level access to core services like email and remote access, a successful exploit could lead to total system compromise. For UK organisations, this carries risks of significant service disruption and potential regulatory scrutiny if data is accessed. 

While Huntress reported finding no evidence of data theft or lateral movement (the process where an attacker moves from one compromised system to others within a network) in the incidents they investigated, the potential for such actions remains high. The speed at which this flaw is being exploited suggests that the window for safe operation is narrow.
