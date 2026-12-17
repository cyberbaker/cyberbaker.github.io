---
title: "Attackers use FortiWeb flaw to create rogue administrator accounts"
description: "A critical FortiWeb vulnerability allows attackers to bypass authentication and create backdoors that remain even after the system is patched."
pubDate: 2026-12-17T07:01:18.481+00:00
track: deep-dive
tags: ["fortinet", "vulnerabilities", "web application firewall", "authentication bypass"]
sources:
  - title: "Hackers exploit critical FortiWeb flaw to create rogue admin accounts"
    url: "https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-fortiweb-flaw-to-create-rogue-admin-accounts/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Patching a vulnerability may not be enough to remove an attacker from your network.\n\nResearchers have found that threat actors are exploiting a critical flaw in Fortinet FortiWeb to create unauthorised administrator accounts. These rogue accounts act as backdoors, allowing access to continue even after the security patch is applied.\n\nThis goes beyond simple data theft. Attackers can use stolen configuration backups to move through your network, expose internal applications, and access sensitive credentials or private keys.\n\n→ Apply Fortinet security updates immediately\n→ Audit all administrative accounts for unauthorised users\n→ Restrict management interfaces from public internet access\n\nRead the full report for more details."
linkedinHashtags: ["CyberSecurity", "Fortinet", "InfoSec", "NetworkSecurity"]
draft: false
---
Attackers are currently exploiting a critical vulnerability in Fortinet FortiWeb to bypass authentication and gain full administrative control over the device. This is not a standard intrusion where an attacker simply steals data and leaves. Instead, researchers at Lava Security have observed threat actors creating rogue administrator accounts. These accounts act as backdoors, allowing attackers to maintain access to the system even after the underlying security flaw has been patched.

## The short version

*   A critical vulnerability (CVE-2026-142383) in FortiWeb allows unauthenticated attackers to bypass security and execute administrative commands.
*   Attackers are using this flaw to create new, unauthorised administrator accounts to maintain long-term access.
*   Patching the software alone is insufficient, as it does not remove any rogue accounts created before the update.
*   Security teams must audit all administrative accounts and review device configurations for signs of compromise.

## How the attack works

The vulnerability, tracked as CVE-2026-142383, is a path traversal flaw within the FortiWeb management GUI (the graphical user interface used by administrators to manage the device). A path traversal vulnerability occurs when a system fails to properly restrict access to specific file directories, allowing users to access files or folders they should not be able to reach. Fortinet describes this specifically as a path confusion vulnerability.

According to Fortinet's security advisory, "An Improper Limitation of a Pathname to a Restricted Directory ('Path Traversal') [CWE-22] in the GUI may allow a remote unauthenticated attacker to bypass the authentication and execute any requests as an administrator".

The attack begins when an attacker sends specially crafted HTTP requests (the standard protocol used to transfer data over the web) to the FortiWeb management interface. This allows them to bypass the login process entirely and gain the ability to perform any administrative operation.

Once they have access, the attacker's primary goal is often establishing persistence. Instead of simply stealing data and exiting, they create new, rogue administrator accounts. This ensures they can log back in later, even if the organisation fixes the original vulnerability by applying a patch.

Lava Security researchers Michael Katchinskiy and Shaul Rachmani observed that this access allows for extensive data exfiltration. During an observed attack, a threat actor obtained a complete configuration backup. These backups are highly sensitive because they often contain administrator password hashes (mathematical representations of passwords used for storage), credentials for other services, and TLS private keys (digital certificates used to secure encrypted communications).

The attacker can then use the FortiWeb WAF (Web Application Firewall) configuration to move laterally through the network. By modifying the WAF settings, they can expose internal web applications that were previously hidden from the public internet. In one observed instance, an attacker used credentials recovered from a stolen configuration to successfully authenticate to an internal web application within just two hours of their initial login.

The vulnerability has a CVSS severity score of 9.8, which is a standard measure used to communicate the severity of security vulnerabilities. Fortinet disclosed and patched the flaw on 9 December, but researchers at Lava Security began observing active exploitation on 15 December. This followed the public release of a proof-of-concept exploit—a piece of code demonstrating how to trigger the flaw—on 13 December.

## Who is affected

The vulnerability impacts Fortinet FortiWeb products. While the specific versions affected are not listed in the available reports, any organisation using the FortiWeb management GUI that has not applied the 9 December patch is at risk.

To determine if your organisation is affected, you should check the version of your FortiWeb appliance against the security advisories provided by Fortinet. If you manage FortiWeb devices, you should also check if your management interfaces are exposed to the public internet. Because the vulnerability allows for remote, unauthenticated access, an exposed interface is a primary entry point for attackers.

Lava Security reported observing exploitation attempts from eight different sources against a FortiWeb honeypot (a decoy system designed to lure and study attackers) deployed shortly before their report. This indicates that the flaw is being actively targeted by multiple actors.

## What defenders should do

Because patching the software does not remove unauthorised accounts that were created before the update, a multi-stage response is required.

To address the immediate risk, Lava Security recommends that administrators:
*   Apply the security updates provided by Fortinet immediately.
*   Restrict access to FortiWeb management interfaces so they are not reachable from the public internet.
*   Review all administrative accounts on the device to ensure no unauthorised users have been added.

If your organisation discovers evidence that a device has been compromised, Lava Security advises that you should assume the device's configuration has been stolen. In this scenario, you should:
*   Rotate all stored credentials that were present on the appliance.
*   Reissue any digital certificates whose private keys were stored on the device.

When investigating a potential breach, security teams should look for indicators of compromise, such as unexpected administrator account names or unusual administrative activity in the logs. Lava Security has shared a list of specific IP addresses and account names associated with the observed attacks in its report.

## Why it matters beyond the security team

For UK organisations, a compromise of this nature carries significant operational and regulatory risks. If an attacker gains access to internal web applications or steals TLS private keys, they can intercept sensitive data or disrupt essential services.

The theft of configuration backups can lead to a cascade of identity issues across the wider network. Stolen credentials may grant access to other systems, much like the "FortiBleed" leak earlier this year, which exposed credentials linked to thousands of firewall URLs. Beyond the immediate technical recovery, the cost of rotating credentials, reissuing certificates, and conducting forensic audits can be substantial. Furthermore, a breach involving the exposure of internal applications may require reporting to the Information Commissioner's Office (ICO) if personal data is involved.
