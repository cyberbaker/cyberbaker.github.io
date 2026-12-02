---
title: "Bazaarvoice data breach exposes customer details of dm customers"
description: "A data breach at service provider Bazaarvoice has exposed the names and email addresses of customers shopping with retailer dm and Noel Leeming."
pubDate: 2026-12-02T07:01:14.573+00:00
track: everyday
tags: ["data breach", "supply chain attack", "customer privacy", "phishing"]
sources:
  - title: "German drugstore dm discloses Bazaarvoice customer data breach"
    url: "https://www.bleepingcomputer.com/news/security/german-drugstore-dm-discloses-bazaarvoice-customer-data-breach/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Hackers accessed the systems of software provider Bazaarvoice to steal customer names and email addresses.\n\nWhile the German retailer dm was not directly attacked, the data of its customers was compromised because dm uses Bazaarvoice to manage product reviews. This is a supply chain attack, where hackers target a third-party service to reach multiple large organisations at once.\n\nThis matters because stolen names and email addresses are often used to create convincing phishing scams. Even if a company you trust has secure internal systems, your data may be held by a partner with different security standards.\n\n→ Treat unexpected emails or texts asking for personal details with caution.\n→ Never share passwords or payment information via email.\n→ Monitor your bank statements for any unauthorised transactions.\n\nRead the full article for more details."
linkedinHashtags: ["DataBreach", "CyberSecurity", "Privacy", "SupplyChain"]
draft: false
---
Customers of the German drugstore retailer dm have been notified that their personal details were exposed during a data breach at Bazaarvoice. Bazaarvoice is a third-party service provider that helps retailers manage product reviews, ratings, and photos.

This incident shows how your information can be compromised even when the company you shop with has not been directly attacked. While dm’s own systems were not breached, the data held by its service provider was accessed by unauthorised parties.

## What happened

Hackers accessed the systems of Bazaarvoice, an American software company, between 15 October and 22 October 2026. dm, which operates 4,240 stores across 14 European countries, learned about the incident on the night of 28 November.

The breach involved information belonging to customers who had placed orders through dm's online store. The specific details exposed depend on the customer's location. In Germany, only first names were leaked, but for customers in Austria and the Czech Republic, both first and last names were included. dm noted that email addresses may also have been exposed.

The retailer stated that account passwords and payment details were not compromised. However, the New Zealand electronics retailer Noel Leeming also reported being affected by the same Bazaarvoice breach. Noel Leeming identified the stolen data as names, email addresses, order numbers, amounts paid, and partial IP addresses (a numerical label that identifies a device on a network).

When dm asked for full details, the service provider assured the retailer that it had blocked the unauthorised access and was working with cybersecurity specialists to investigate. It remains unknown who is responsible for the attack or how many other clients of Bazaarvoice have been affected.

## Why it matters

For the individuals affected, the primary risk is the use of their personal details in targeted scams. When hackers obtain names and email addresses, they can craft more convincing phishing (fraudulent attempts to obtain sensitive information by disguising as a trustworthy entity in electronic communication) messages.

For organisations, this incident shows that security is often dependent on the third parties a business relies on. Even if a company maintains high standards for its own internal systems, a vulnerability in a partner's software can still lead to a leak of customer data.

While dm has reported no indications that the data has been misused, the loss of order details and names provides a foundation for identity-based fraud. Because many large retailers use similar review platforms, this incident shows that customer data often travels to various service providers beyond the primary retailer.

## How this kind of attack works

This type of incident is known as a supply chain attack. It occurs when attackers do not target a large company directly, but instead target a smaller, specialised company that the large company uses for a specific task.

In this case, dm is the primary retailer, but it uses Bazaarvoice to handle customer reviews. To make this process work, dm shares certain customer details with Bazaarvoice so the service can link a review to a specific purchase.

The hackers did not break into dm's main systems. Instead, they gained access to the systems of the service provider. Because the retailer had shared customer details with that provider to facilitate the review process, those details were available for the hackers to collect. Once the hackers gained access to the service provider's systems, they could collect the names, email addresses, and order information stored there.

## What you can do

* **Treat unexpected communications with caution.** If you receive an email or text that asks for personal information, even if it looks like it is from a brand you use, do not click any links.
* **Never share passwords or payment details via email.** Legitimate companies will not ask you to provide your password or credit card numbers through an email response.
* **Monitor your accounts for unusual activity.** Regularly check your bank statements and online retail accounts for any transactions or changes you did not authorise.
* **Report suspicious messages.** In the UK, you can forward suspicious emails to report@phishing.gov.uk and suspicious text messages to 7726.

## The bigger picture

This breach follows a pattern where attackers target service providers to reach multiple large organisations at once. Because one software company can serve thousands of retailers, a single successful attack can have a wide-reaching effect.

As companies continue to integrate third-party tools into their websites, the number of places where your data is stored continues to grow. Watch for notifications from any service you use, as a breach at a provider can affect you even if you do not shop with them directly every day.
