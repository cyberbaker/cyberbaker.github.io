---
title: "Automated kit hijacks Microsoft 365 accounts in 18 seconds"
description: "A new phishing kit called Hostile Harbor uses automation to bypass multi-factor authentication and take control of Microsoft 365 accounts."
pubDate: 2026-12-16T07:01:22.028+00:00
track: everyday
tags: ["microsoft 365", "phishing", "cyber security", "account takeover"]
sources:
  - title: "Phishing kit hijacks 2,800 Microsoft 365 accounts in automated attacks"
    url: "https://www.bleepingcomputer.com/news/security/phishing-kit-hijacks-2-800-microsoft-365-accounts-in-automated-attacks/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "An attacker can gain full control of a Microsoft 365 account in as little as 18 seconds.\n\nResearchers have identified a new phishing kit named Hostile Harbor. It uses an automated process to intercept authentication tokens, allowing attackers to bypass standard multi-factor authentication. This kit has already been used to take over thousands of accounts across hundreds of different organisations.\n\nFor business owners, this means that simply approving a notification on a mobile phone may not be enough to stop a breach. Once inside, attackers can access sensitive files, impersonate staff, and create rules to hide their activity from your inbox.\n\n→ Use phishing-resistant MFA, such as physical security keys.\n→ Limit the ability for users to grant permissions to new third-party applications.\n→ Monitor for unexpected new device registrations or suspicious inbox rules.\n\nRead the full article for more details."
linkedinHashtags: ["Microsoft365", "Phishing", "CyberSecurity", "BusinessSecurity"]
draft: false
---
An attacker can gain full control of a Microsoft 365 account in as little as 18 seconds. This speed is possible because a new automated system can hijack the very security measures intended to protect users.

For a business owner or an employee, this means that simply approving a notification on a mobile phone might not be enough to stop a breach. If you click a link in a convincing email and approve a login request, an attacker could be inside your organisation's files and emails almost instantly.

## The Hostile Harbor attacks

Researchers at the security company Huntress identified a malicious phishing kit named Hostile Harbor. This kit has been used to automate more than 2,800 Microsoft 365 account takeovers across 265 different organisations. While the activity was identified in September, some reports suggest these attacks may have been occurring since February.

The attackers use an adversary-in-the-middle (AitM) technique. This is a method where the attacker sits between the user and the legitimate service, intercepting information as it passes through. To stay hidden, the kit uses legitimate services like Google, OneDrive, and Microsoft’s own authentication platform to redirect victims to fake sign-in pages.

Huntress noted that "the attack chain features significant developments in tradecraft." The kit is highly efficient; in roughly 80% of the cases observed, the attackers followed a fully automated path to take over the account. Once inside, they attempt to access mailboxes, SharePoint, and administrative services. They often create rules in the victim's inbox to hide incoming emails, helping them stay undetected.

## Why it matters

These attacks are particularly dangerous because they bypass standard multi-factor authentication (MFA), which is the extra layer of security—such as a code or a notification—required after entering a password. The kit intercepts the authentication token, which is the digital proof that a user has successfully logged in.

For organisations in the UK, the consequences of such a breach can be severe. An attacker with access to a Microsoft 365 account can steal sensitive company data, impersonate staff to scam clients, or move deeper into the organisation's network. Because the kit can register a fake authenticator named ‘NO_DEVICE’ to the account, the attacker can maintain access even if the original user changes their password or tries to revoke their current session.

## How this kind of attack works

The attack usually begins with a deceptive email. These messages often appear to come from a trusted business contact and include attachments like an invoice or a request for an electronic signature.

When the recipient clicks the link, they are not taken to a malicious website immediately. Instead, the kit uses legitimate services to redirect them to a phishing page that looks exactly like a standard Microsoft sign-in screen. To avoid being caught by security software, the kit uses "residential proxies," which are digital tools that make the attacker's connection appear to be coming from a normal home internet connection in the victim's local area.

If the victim enters their credentials and approves the MFA prompt on their phone, the kit captures the resulting token. The kit then uses this token to log in via OAuth (a standard that allows different software programmes to share user information securely). The kit also relays the victim's password through these local proxies to evade location-based security blocks.

The process is incredibly fast. Researchers at Huntress found that the median time for a follow-on sign-in from a different datacenter address was 3.5 minutes. In the quickest instance recorded, the attacker hit Office.com just 18 seconds after the kit's first sign-in.

## What you can do

* **Adopt phishing-resistant MFA.** Using physical security keys (FIDO2) or passkeys is more effective than standard mobile app notifications because they are much harder to intercept.
* **Restrict OAuth applications.** Limit the ability for users to grant permissions to new third-party applications, as attackers use these to maintain a foothold in your system.
* **Monitor for unusual account activity.** Look for unexpected new device registrations, suspicious inbox rules that hide emails, or multiple sign-ins coming from the same data centre address.
* **Watch for unusual authentication failures.** Monitoring for rapid session handoffs or unusual OAuth authentication failures can help identify an ongoing attack.
* **Act quickly if a breach is suspected.** If you confirm an account has been compromised, you must revoke all active sessions, refresh all security tokens, and reset the user's password immediately.

## The bigger picture

The use of Hostile Harbor reflects a trend where attackers use highly automated kits to target the specific ways we authenticate our identities. These tools are designed to evade traditional security filters by using legitimate infrastructure and mimicking local internet traffic. To defend against this, organisations should look for signs of unexpected authenticator registrations or unusual patterns in how accounts are being accessed.
