---
title: "AI tool used to hijack gaming sites and spread Windows malware"
description: "A Russian-speaking operator used AI to compromise five gaming and software websites, replacing legitimate download links with malicious files."
pubDate: 2027-01-01T07:01:28.506+00:00
track: everyday
tags: ["malware", "ai security", "cyber attack", "software security"]
sources:
  - title: "Russian-language operator leverages Agentic Offensive Framework to swap downloads on ROM, game-mod, and software sites for malware"
    url: "https://censys.com/blog/agentic-offensive-framework-rom-game-mod-malware/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "An attacker used an AI agent to change over 120,000 web pages to distribute malware.\n\nA Russian-speaking operator hijacked five gaming and software download sites, including Vimm’s Lair and Windows10Download. By using an AI tool, the attacker was able to automate the process of finding vulnerabilities and replacing legitimate download links with malicious installers.\n\nThis matters because the malware is designed to look like the files you expect to find, such as game mods or ROMs. If you run these files, you could install a bot that gives a remote attacker control over your Windows computer.\n\n→ Check file extensions to ensure you are not downloading unexpected .exe files inside .zip folders.\n→ Run a full system scan if you have recently used these specific websites.\n→ Keep your antivirus software active to detect known malicious loaders.\n\nRead the full article for more details."
linkedinHashtags: ["CyberSecurity", "Malware", "ArtificialIntelligence", "WindowsSecurity"]
draft: false
---
A Russian-language operator recently hijacked five gaming and software download websites to distribute Windows malware. The attacker used an AI-driven tool to carry out the campaign, changing tens of thousands of web pages to redirect users to malicious files.

If you frequently download ROMs (files that allow you to play older video games on modern hardware), game mods, or software from these sites, you may have inadvertently downloaded a program designed to take control of your computer. The malware was specifically disguised to look like the legitimate files you expected to find.

## The hijacking of download sites

Between 23 October 2026 and 22 December 2026, a Russian-speaking operator used an AI penetration-testing agent called PentestCode to attack various websites. While this agent is an open-source tool designed to find security weaknesses, the operator used it to carry out an offensive campaign.

According to researchers at Censys, the operator's goal was to "substitute the sites’ download file links so that downloads serve the operator’s own Installer-setup.exe". The attack targeted five specific sites: Vimm’s Lair, MyRealGames, Ziperto, Windows10Download, and ETS2World. The scale of the changes was significant; for example, the operator updated 13,442 software listings on Windows10Download and added scripts to 129,444 game pages on Vimm’s Lair.

The operator also accessed account data from MemuPlay and an application used by SoftDeluxe employees. On Vimm's Lair, the attacker went to great lengths to stay in control by creating administrator accounts and setting up "watchdog" scripts. These scripts were designed to automatically reinstall the malicious code if it was deleted by the site owners.

## Why it matters

The primary danger lies in how the malware disguises itself. The attacker renamed the malicious files to look like legitimate game files, often appending a .zip extension to make them appear as standard compressed folders.

If you run these files, you may install a "loader"—a small program that sets up more dangerous software—which then installs a bot that gives a remote attacker control over your Windows computer. This bot is designed to be difficult to remove; it can tell if it is being analysed by security researchers and can even cause Windows to crash if someone tries to stop it.

For those managing websites, the theft of account data and the use of AI to find vulnerabilities shows that attackers are finding ways to scale their activities. While the reporting does not mention any UK impact, the ability for an attacker to use AI to rapidly find and exploit flaws in web software means that any organisation hosting downloadable content faces this type of risk.

## How this kind of attack works

The attacker did not manually hack every single page. Instead, they used an "agentic framework," which is a type of AI that can be given a high-level goal and then determines the individual steps required to achieve it.

First, the AI scanned the target websites to find technical flaws. It used methods such as SQL injection (a way to trick a website's database into revealing or changing information) and exploited vulnerabilities in specific plugins, such as WP Rocket.

Once the AI found a way in, it took control of the website's files or database. The operator then used the agent to find download buttons on the site and change the links behind them. Instead of the button leading to a game or a piece of software, it led to the attacker's malicious installer. This allowed the attacker to turn a trusted website into a delivery service for malware.

## What you can do

* **Check file extensions carefully.** If you expect to download a single game file but receive a .zip file that contains an .exe (an executable file that runs a program), be extremely cautious.
* **Use reputable security software.** Ensure Microsoft Defender or your preferred antivirus is active, as these tools are designed to detect known malicious loaders.
* **Verify website integrity.** If a site that usually works perfectly suddenly shows unusual behaviour or asks you to download something in an unexpected format, avoid it.
* **Monitor your downloads.** If you have recently downloaded software from these specific sites, run a full system scan with your antivirus software.

## The bigger picture

This campaign shows attackers using AI agents to automate the parts of a cyber attack that usually require a lot of manual effort, such as finding vulnerabilities and updating thousands of web pages. By using AI to perform these tasks, a single operator can strike many targets much faster than before. 

The use of these automated tools means that the speed at which websites can be compromised may increase. Watch for reports on how attackers are using specialised AI agents to target specific types of web software.
