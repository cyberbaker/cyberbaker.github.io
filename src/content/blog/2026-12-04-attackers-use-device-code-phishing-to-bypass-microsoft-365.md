---
title: "Attackers use device code phishing to bypass Microsoft 365 security"
description: "A new phishing campaign allows attackers to register rogue devices on Microsoft 365, giving them persistent access even after password resets."
pubDate: 2026-12-04T07:01:38.452+00:00
track: everyday
tags: ["phishing", "microsoft 365", "cyber security", "identity theft"]
sources:
  - title: "Microsoft 365 attackers are bypassing password resets by registering their own rogue devices"
    url: "https://www.csoonline.com/article/4256610/microsoft-365-attackers-are-bypassing-password-resets-by-registering-their-own-rogue-devices.html"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Attackers have registered over 450 rogue devices within Microsoft environments to maintain access to stolen data.\n\nInstead of stealing passwords, criminals are using a technique called device code phishing. They trick users into entering a code that registers an unauthorised Windows device to the company's Microsoft Entra ID system.\n\nThis is a serious issue for businesses because a standard password reset will not kick the attacker out. Once they have registered their own device, they hold a digital token that allows them to stay logged into services like OneDrive and SharePoint indefinitely.\n\n→ Only enter device codes if you personally started the sign-in process\n→ Use phishing-resistant MFA like FIDO2 security keys\n→ Regularly audit your system for unauthorised registered devices\n\nRead the full article for more details."
linkedinHashtags: ["Microsoft365", "Phishing", "CyberSecurity", "SmallBusiness"]
draft: false
---
Attackers are using a method to bypass standard security measures by tricking people into approving their own devices on Microsoft 365. Instead of stealing a password, they convince a user to authorise a device that the attacker controls.

This means that even if a business changes a compromised user's password, the attacker can remain logged in. This creates a persistent connection that standard security resets often fail to break.

## What happened

Researchers at the managed detection and response (MDR) company Huntress have identified an ongoing phishing campaign that began in November. The attackers use a technique called device code phishing to register unauthorised Windows devices within Microsoft Entra ID (the system Microsoft uses to manage identities and access).

According to the researchers, the campaign has affected 305 organisations and resulted in more than 450 rogue devices being surfaced in Entra ID. These devices were registered to 326 different identities. The attackers appear to use an open-source framework called ROADtools to interact with the Microsoft environment and register these devices.

The primary goal of the campaign is to steal data from services such as OneDrive, SharePoint, and Exchange. While the researchers have identified the methods being used, they have not yet been able to tie the activity to a specific named group.

## Why it matters

This attack bypasses traditional defences by targeting the way we stay logged in. When an attacker successfully registers a rogue device, they obtain a Primary Refresh Token (PRT). This is a long-lived credential that allows a user to sign into Microsoft 365 apps without being prompted for a password or multi-factor authentication (MFA, a security process that requires two or more pieces of evidence to prove your identity) again.

Frank Dickson of Dickson Research noted that "changing the locks does not help when the burglar installed his own door." Because the attacker holds a valid token, simply resetting a user's password will not kick them out of the system.

For organisations in the UK, this means attackers can gain a foothold to impersonate employees, access sensitive emails, and steal files. They can maintain this access quietly, moving through the organisation's environment long after the initial breach.

## How this kind of attack works

The attack exploits a feature called the "device code flow". This process was originally designed for devices that do not have a keyboard, such as smart TVs or printers, allowing them to sign in by entering a code on a different device.

In this phishing scenario, the attacker starts a sign-in process and generates a code. They then contact the victim, often using social engineering to make the request seem like a routine task, such as joining a meeting or accessing a document. The victim is directed to a legitimate Microsoft authentication page and asked to enter the code.

When the victim enters the code, they are not just logging themselves in; they are effectively giving the attacker permission to register a new device. Once the victim approves the code, the attacker receives a session token (a digital key that proves a user has already logged in and allows them to access services without re-entering credentials). The attacker then uses this token to register their own Windows device in the victim's environment, granting them a "back door" into the account.

## What you can do

If you are an individual user or managing a small business, you can take these practical steps to protect your accounts:

* **Verify all sign-in requests.** Only enter device codes if you personally initiated the sign-in process or are certain the request is from a trusted source.
* **Implement phishing-resistant MFA.** Using FIDO2 security keys or passkeys provides a much higher level of protection than standard text message or app-based codes.
* **Search sign-in logs.** Security administrators should search both interactive and non-interactive Entra sign-in logs for suspicious device code authentications.
* **Audit your environment.** Regularly check for suspicious inbox rules, unauthorised registered devices, and unknown MFA methods.
* **Revoke sessions and delete rogue devices.** If you suspect a breach, you must manually delete the rogue devices from Entra ID and revoke all active user sessions to ensure the attacker is truly removed.
* **Restrict device code sign-ins.** If your organisation has Entra ID P1 licensing or above, use Conditional Access policies to disable device code authentication for any users who do not strictly need it.

## The bigger picture

This campaign reflects a trend where attackers move away from stealing passwords and instead focus on stealing "identities" and "sessions". As security becomes more reliant on device-based trust, attackers are finding ways to subvert that trust by making the user the unwitting accomplice.

To stay protected, organisations must move beyond simple password resets and ensure they are monitoring for unauthorised device registrations and suspicious session activity. Watch for any unusual device registrations in your identity management systems.
