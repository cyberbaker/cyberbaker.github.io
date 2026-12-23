---
title: "Yazio data breach exposes health details of 26.5 million people"
description: "Personal health data, including weight and dietary goals, has been exposed in a Yazio data breach. Learn how this could lead to targeted scams."
pubDate: 2026-12-23T07:01:54.800+00:00
track: everyday
tags: ["data breach", "phishing", "privacy", "health technology"]
sources:
  - title: "Yazio data breach exposes personal data of 26.5 million users"
    url: "https://www.bleepingcomputer.com/news/security/yazio-data-breach-exposes-personal-data-of-265-million-users/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "A data breach at the calorie-tracking app Yazio has potentially exposed the personal health information of 26.5 million people.\n\nAttackers accessed an internal data analytics environment, gaining access to email addresses, weight, height, dietary goals, and location data. While passwords and credit card numbers were not taken, the stolen information is highly specific.\n\nThis matters because scammers can use these personal details to create very convincing phishing messages. By referencing your actual weight or subscription history, they can trick you into revealing even more sensitive data.\n\n→ Treat any unexpected emails or texts asking for personal information with suspicion.\n→ Verify any messages mentioning your health goals through the official Yazio app instead of clicking links.\n→ Reconnect any Polar service integrations if you use them with the app.\n\nRead the full article for more details."
linkedinHashtags: ["DataBreach", "CyberSecurity", "Privacy", "Yazio"]
draft: false
---
At least 26.5 million people may have had their personal health and contact information exposed following a data breach at the calorie-tracking app Yazio. The compromised details include sensitive information such as weight, height, dietary goals, and location data like cities and postal codes.

This incident matters because even though financial details were not taken, the information that was exposed can be used to create very convincing scams. If a criminal knows your recent dietary habits or your subscription history, they can craft messages that look legitimate to trick you into giving up more sensitive data.

## What happened

The compromise occurred on 15 November within an internal data analytics environment (a system used by a company to process and study large sets of information). Yazio, a German health and fitness software company, discovered the breach three days later. The company first disclosed the incident on 2 December.

According to Yazio, the potentially exposed data includes email addresses, weight, height, dietary goals, city and postal code, and subscription or invoice information. It also includes data associated with connected services, such as Polar. The company has stated that passwords, full credit card numbers, and bank account numbers were not compromised, and no user data was modified or deleted.

Yazio has since blocked the unauthorised access, replaced compromised credentials and keys, and revoked Polar integration tokens. The company has also contracted external cybersecurity experts to assist with remediation (the process of fixing the damage and improving security). While Yazio said it has found no evidence that the exposed data was published online or misused, the company has not specified how the breach occurred or who was responsible.

The company is working to notify all affected users via email, though it noted that users who use the app without an account or those who have previously deleted their accounts may be unreachable.

## Why it matters

The primary risk for users is the potential for targeted phishing. Phishing is a type of scam where criminals send fraudulent messages to trick people into revealing sensitive information or installing malware (malicious software designed to damage or gain unauthorised access to a device).

Because the stolen data includes specific details like dietary goals and invoice information, scammers can make their messages appear highly personal and authentic. For example, a fraudulent email might reference a genuine subscription amount or a specific health goal to gain your trust. This makes it harder for the average person to distinguish between a real message from Yazio and a scam.

For users in the UK or elsewhere, this type of data exposure often leads to more sophisticated identity theft attempts or social engineering, where a criminal uses psychological manipulation to trick you into performing an action, such as transferring money or revealing a password.

## How this kind of attack works

In this specific incident, the breach did not target the main part of the app that you use to log your meals. Instead, the attackers accessed an internal data analytics environment. Companies often move data from their primary, highly protected systems into these secondary, specialised areas to run reports, study user trends, or improve their services.

The attack follows a specific pattern. First, an unauthorised party gains access to this secondary environment. This might be done by stealing credentials (usernames and passwords) or keys (digital codes used to grant access to systems) that were used to manage the analytics tools. 

Once inside this environment, the attacker is not just looking at one person at a time. Because analytics environments are designed to hold large, organised datasets, the attacker can extract massive batches of information at once. They can pull email addresses, physical measurements, and location data from millions of users in a single operation. 

This stolen information is then used to build a profile of a victim. Instead of sending a generic "Dear Customer" email, a scammer can use the specific details they have stolen—such as your exact weight or your last invoice date—to make their communication feel like a natural, legitimate part of your existing relationship with the service.

## What you can do

* **Be cautious of unsolicited communications.** Treat any unexpected email or text that asks for personal information or directs you to a login page with suspicion.
* **Check for personalised details in scams.** If you receive a message that mentions your specific weight, height, or recent subscription details, verify it through the official Yazio app or website rather than clicking links in the message.
* **Reconnect Polar integrations.** If you use Polar services with the app, Yazio advises that you should reconnect them to re-synchronise your data.
* **Report suspicious messages.** If you receive a suspicious communication that appears to be related to Yazio, you can forward it to help@yazio.com.

## The bigger picture

The reporting does not mention any specific impact on UK organisations, but the scale of this breach involves a company with over 50 million downloads on Google Play alone. This incident shows that even when primary account security like passwords remains intact, secondary systems used for business intelligence can become significant targets. Watch for any official updates from Yazio regarding the specific contents of the data they have accessed.
