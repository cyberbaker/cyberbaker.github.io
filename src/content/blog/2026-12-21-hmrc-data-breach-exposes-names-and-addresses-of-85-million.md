---
title: "HMRC data breach exposes names and addresses of 8.5 million people"
description: "Hackers accessed HMRC call centre records through an unpatched software flaw. Millions of people may be at risk of targeted phishing and scams."
pubDate: 2026-12-21T07:01:20.034+00:00
track: everyday
tags: ["data breach", "hmrc", "phishing", "vulnerabilities", "cyber security"]
sources:
  - title: "British tax agency was hacked and never told 8.5 million people their data was stolen"
    url: "https://therecord.media/british-tax-agency-hacked-and-never-told-victims"
    publisher: "AWS Security Bulletins"
aiAssisted: true
linkedin: "The names and addresses of 8.5 million people have been stolen from HMRC records.\n\nHackers exploited a known software flaw that HMRC had not patched. This allowed them to access call centre records, including the dates and times people contacted the agency. Because HMRC did not notify the public, many people are unaware their details are in the hands of criminals.\n\nThis data can be used to carry out targeted phishing attacks. Scammers may use your personal details to make fraudulent calls, emails, or texts seem more convincing.\n\n→ Treat any unexpected contact from HMRC with high suspicion.\n→ Do not click links or open attachments in unexpected messages.\n→ Report suspicious texts to 7726 or suspicious emails to report@phishing.gov.uk.\n\nRead the full article for more details."
linkedinHashtags: ["DataBreach", "HMRC", "CyberSecurity", "Phishing", "UKNews"]
draft: false
---
The names and addresses of 8.5 million people have been stolen from the records of His Majesty’s Revenue and Customs (HMRC). This information was taken from call centre records, which included the specific dates and times people contacted the agency.

For those affected, the theft happened without their knowledge. HMRC did not inform the public that their personal details had been compromised, leaving millions unaware that their data is now in the hands of unknown actors.

## What happened

The breach occurred because HMRC failed to fix a known flaw in an Oracle WebLogic server, which is software used to run web applications. This specific vulnerability, identified as CVE-2017-10271, was first disclosed in 2017.

HMRC learned that this flaw existed in its own systems in March 2023 after a third party reported it. The agency decided not to patch the server at that time, judging the risk "acceptable" because it intended to move its data out of that specific data centre shortly. However, that migration was delayed.

Later in 2023, hackers exploited the unpatched flaw to enter HMRC’s networks. They extracted data on multiple occasions and remained active in the systems until at least 25 October 2023. HMRC did not detect the intrusion itself; instead, the National Cyber Security Centre (NCSC) alerted the agency to the breach in January 2024.

The Information Commissioner’s Office (ICO), Britain’s data protection watchdog, found that HMRC violated data protection legislation between 2018 and 2024. HMRC eventually began patching the systems in February 2024 and finished the process in December 2024.

## Why it matters

The stolen information—names, addresses, and call timestamps—can be used by criminals for further attacks. HMRC’s own reports warned that this data could be sold on the dark web or used to target individuals with phishing (fraudulent communications designed to trick people into revealing sensitive information).

While HMRC’s Permanent Secretary, John-Paul Marks, stated that no customer accounts were accessed and there is no evidence of financial loss to taxpayers, the risk remains. Because the 8.5 million affected people have not been notified, they cannot easily tell if a suspicious message is a direct result of this specific theft.

The ICO noted that without notification, people may be unable to link any harm they experience to this breach. For those in the UK, this means a loss of control over personal details that could lead to long-term targeting by scammers.

## How this kind of attack works

This attack relied on a failure to maintain software updates. Software is written by developers, but as new ways to break into that software are discovered, developers release "patches." A patch is a piece of code designed to fix a security flaw.

In this instance, the vulnerability was "easily exploitable," meaning a hacker does not need advanced skills to use it. An attacker typically starts by scanning the internet for organisations running specific, outdated software, such as the Oracle WebLogic server. Once they find a server with a known flaw, they use a specific piece of code to trick the server into giving them access.

After gaining entry, the attacker stays in the network, moving through different systems to find valuable data. This allows them to remain active for months without being noticed. Finally, the attacker copies the data they want and moves it out of the organisation's network. In this case, the attackers also tried to use a second unpatched vulnerability to gain even more access, though that specific attempt failed.

## What you can do

* **Be wary of unexpected communications.** Treat any unexpected calls, emails, or texts claiming to be from HMRC with high suspicion.
* **Do not click suspicious links.** Avoid clicking links or opening attachments in messages from agencies if you were not expecting them.
* **Protect your personal information.** Never share sensitive details over the phone or via text unless you are certain of the identity of the person contacting you.
* **Report suspicious activity.** If you receive a suspicious text, forward it to 7726; if you receive a suspicious email, you can forward it to report@phishing.gov.uk.

## The bigger picture

This incident demonstrates the risks associated with legacy systems, which are older technologies that are often harder to secure and maintain. HMRC expects to close its remaining legacy data centres by 2028.

Until those systems are fully replaced, the primary concern for the public is the potential for targeted scams. Watch for any communications that create a sense of urgency or ask for immediate action regarding your taxes.
