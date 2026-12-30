---
title: "Scammers use free Google and Cloudflare services to host phishing"
description: "Cybercriminals are hosting fraudulent pages on reputable platforms like Google and Cloudflare to bypass security filters and trick users."
pubDate: 2026-12-30T07:01:21.180+00:00
track: everyday
tags: ["phishing", "cybercrime", "online security", "fraud"]
sources:
  - title: "Phishers favor free services provided by Google and Cloudflare"
    url: "https://www.helpnetsecurity.com/2026/12/30/phisheye-phishing-website-hosting-report/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Over 80% of phishing indicators hosted on free platforms come from just four providers: Google, Cloudflare, Vercel, and GitHub Pages.\n\nResearchers have found that attackers are no longer just registering suspicious domain names. Instead, they are using free services to host fake login pages on subdomains that look legitimate. Because these sites use trusted addresses and valid security certificates, they often bypass traditional security filters.\n\nThis is a risk for anyone using social media, banking, or cryptocurrency services. For small businesses, these subdomains can appear trustworthy to automated systems, making it easier for criminals to steal credentials.\n\n→ Check the full URL to ensure the page is on the official domain.\n→ Never enter passwords or recovery phrases on a site reached via an unexpected link.\n→ Use multi-factor authentication on all important accounts.\n\nRead the full article for more details."
linkedinHashtags: ["CyberSecurity", "Phishing", "OnlineSafety", "SmallBusiness"]
draft: false
---
Cybercriminals are increasingly using free, reputable web services to host their scams. By hosting malicious pages on platforms like Google or Cloudflare, they can trick people into believing a website is safe simply because it uses a familiar web address.

This makes it harder for traditional security tools to spot the fraud. If you receive a link that looks like it belongs to a trusted provider, you should treat it with extra caution.

## What happened

Researchers at PhishEye analysed 29,300 phishing indicators—digital traces of fraudulent activity—collected between 15 July and 20 October 2026. They found that 9,169 of these indicators were hosted on free online platforms, such as website builders, hosting, and storage services.

The analysis showed that Google services were the most frequent host, followed by Cloudflare, Vercel, and GitHub Pages. These four providers accounted for 83.1% of all indicators found on free platforms. Specifically, Firebase Hosting recorded 2,118 indicators, while Cloudflare Pages recorded 1,985. Other services used included Blogger, Google Sites, and Google Docs and Forms.

The researchers noted that "the numbers are counts of unique indicators, not of attacks, emails or victims" and added that "each source sees a different slice of phishing". The study identified that gaming and social media platforms were targeted more frequently than enterprise login services. For example, Meta's brands, including Instagram and WhatsApp, accounted for 1,008 indicators, while Microsoft accounted for 291. Cryptocurrency wallet providers, such as Ledger, Trezor, and MetaMask, collectively accounted for 351 indicators.

## Why it matters

This trend matters because attackers are exploiting the "reputation" of major companies. When a scammer hosts a fake login page on a Google or Cloudflare subdomain, the web address may appear legitimate to both users and automated security filters.

For individuals, this increases the risk of losing access to social media accounts or cryptocurrency funds. In some cases, attackers create fraudulent recovery pages that ask for the secret phrases needed to access digital wallets. 

For small businesses and organisations, these scams can bypass security controls that usually flag newly registered domains. Because these subdomains can be created in seconds and include valid TLS certificates (the technology that provides the padlock icon and encrypted connections in a browser), they can look indistinguishable from genuine sites.

## How this kind of attack works

In a traditional phishing attack, a criminal might register a suspicious-looking domain name, such as "login-secure-bank.com". Many security systems are trained to watch for these newly created, unknown domains.

Instead of doing this, attackers use free services to create subdomains. For example, they might use a service like Google Sites to create a page that looks like a legitimate login screen. Because the main address ends in "google.com", security filters may view the site as trustworthy.

The process is fast and inexpensive. Attackers do not need to purchase a domain or provide payment details; they simply sign up for a free account and set up their page. Within seconds, the site is live and carries a valid TLS certificate. This gives the user a false sense of security, as the browser shows a "secure" connection, even though the content on the page is designed to steal credentials.

## What you can do

* **Check the full URL carefully.** Look past the initial part of the web address to see if the specific page is actually hosted on the official domain of the service it is imitating.
* **Be wary of requests for sensitive data.** Never enter recovery phrases, passwords, or personal details on a site reached via a link in an unexpected message, especially if it is hosted on a free platform.
* **Use multi-factor authentication (MFA).** Enabling an extra layer of security, such as a code sent to your mobile phone, can prevent attackers from accessing your accounts even if they steal your password.
* **Report suspicious communications.** If you encounter a phishing attempt in the UK, you can forward suspicious emails to report@phishing.gov.uk or scam texts to 7726.

## The bigger picture

The data suggests that attackers are moving away from buying their own domains and are instead "piggybacking" on the established trust of major web providers. This allows them to stay hidden from public phishing feeds and bypass traditional defences. As these methods become more common, the distinction between a trusted platform and a malicious page hosted on that platform will become increasingly blurred. Watch for any unexpected requests for sensitive information, even if the website address looks familiar.
