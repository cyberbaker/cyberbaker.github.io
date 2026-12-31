---
title: "Unpatched flaws in ByteDance UI-TARS AI agent allow command execution"
description: "Attackers are exploiting vulnerabilities in the UI-TARS AI agent. Because the project is archived, the version on npm remains unpatched and unsafe."
pubDate: 2026-12-31T07:01:22.665+00:00
track: deep-dive
tags: ["vulnerabilities", "ai security", "software supply chain", "bytedance"]
sources:
  - title: "Hackers exploit critical RCE flaw in ByteDance AI agent"
    url: "https://www.bleepingcomputer.com/news/security/hackers-exploit-critical-rce-flaw-in-bytedance-ai-agent/"
    publisher: "Unknown"
aiAssisted: true
linkedin: "Attackers are actively exploiting a critical flaw in the UI-TARS AI agent to run unauthorised commands on systems.\n\nByteDance has archived the UI-TARS project, meaning the version currently available via npm remains unpatched. This leaves organisations using the tool for automated tasks exposed to remote command execution and DNS rebinding attacks.\n\nBecause the official package manager was never updated with a fix, simply installing the latest version will not protect your environment. If your developers or automated workflows use this software, you may need to take immediate action to isolate your systems.\n\n→ Switch all affected MCP servers from HTTP mode to stdio mode\n→ Remove or isolate any UI-TARS servers that cannot be switched\n→ Rotate all SSH keys and cloud credentials stored on affected systems\n\nRead the full analysis here."
linkedinHashtags: ["CyberSecurity", "AISecurity", "InfoSec", "SoftwareSecurity"]
draft: false
---
A critical vulnerability in UI-TARS, an open-source AI agent project from the Chinese company ByteDance, is being actively exploited by attackers. UI-TARS is a tool designed to allow AI to operate computers autonomously through graphical user interfaces (GUIs), which are the visual elements like icons and windows that users interact with. Because the software is widely used, with 40,000 stars and over 4,000 forks on GitHub, the risk of exposure is significant. 

Organisations using this project for automated tasks should be aware that a fix for the primary flaw was never released to the package manager used by developers. This means the version currently available for installation remains broken. The project was archived by ByteDance on 9 November, which suggests that official security updates may no longer be forthcoming.

## The short version

*   A critical flaw (CVE-2026-81735) in the UI-TARS AI agent allows attackers to run commands on a system without any authentication.
*   The vulnerability is being actively exploited, and the current version available via npm (the standard software registry for JavaScript) remains unpatched.
*   A second, unpatched issue (GHSA-h392-jwjc-v348) allows attackers to target servers via DNS rebinding, a technique where a malicious website tricks a browser into communicating with a private internal server.
*   The project was archived by ByteDance on 9 November, meaning further official updates are unlikely.

## How the attack works

The primary vulnerability, identified as CVE-2026-81735, affects Model Context Protocol (MCP) servers. These are components that allow AI models to interact with local data and tools. When these servers are launched in HTTP mode—a standard way for computers to communicate over a network—they inadvertently listen on all network interfaces. While the documentation suggests they should only listen to "localhost" (the computer itself), researchers at Pluto Security found they are actually accessible to anyone on the network.

Because these servers do not require authentication, an attacker who can reach the server can execute arbitrary shell commands (text-based instructions for the computer's operating system) with the same privileges as the person running the software. Furthermore, the filesystem server within the project allows unauthorised reading and writing of files within certain configured directories.

Researchers at Pluto Security also identified a second problem, GHSA-h392-jwjc-v348. This is a DNS rebinding issue caused by a lack of Host header validation. A Host header is a piece of data in a web request that tells the server which specific website the user is trying to reach. Without this validation, a malicious webpage or a browser extension with sufficient permissions can trick a user's browser into sending commands to an MCP server that is supposed to be hidden on the local network.

Pluto Security demonstrated how these two flaws could be used in an exploitation chain. An attacker could use the first flaw to compromise a server and then use the second flaw to move laterally (moving from one system to another within a network) from that compromised server to a developer's laptop.

## Who is affected

The vulnerability specifically affects anyone using the UI-TARS npm package, particularly version 1.2.4, which remains vulnerable. This is particularly problematic because, according to Pluto Security, "installing @latest still gave us the vulnerable code" as of 28 December 2026. On GitHub, the patched source code carries the same release number, 1.2.4, which may cause confusion for developers attempting to verify if they have applied the fix.

Organisations are at risk if they run MCP servers in HTTP mode that are accessible via a network. This includes any environment where the filesystem server is configured to allow file access. If your development teams or automated workflows rely on the UI-TARS project to manage computer interfaces, you may be exposed. The current state of the software means that even if a developer believes they are using the most recent version, they may still be running the vulnerable code.

## What defenders should do

Because the software is archived and the fix was never published to the npm registry, standard updates will not resolve the issue. Researchers recommend the following actions:

*   Switch all affected MCP servers from HTTP mode to stdio mode (a method of communication using standard input and output that does not rely on a network).
*   Remove or isolate any UI-TARS servers that cannot be switched to stdio mode.
*   Investigate all potentially exposed systems for any signs of unauthorised activity.
*   Rotate all accessible SSH keys (secure methods for logging into remote computers), cloud credentials, and authentication tokens that were stored on or accessible by the affected systems.

The threat intelligence platform VulnCheck added CVE-2026-81735 to its Known Exploited Vulnerabilities (KEV) catalog on 26 December after detecting active exploitation attempts. This indicates that the flaw is not just a theoretical risk but is being used by attackers in the wild. While Pluto Security notes that the latest versions of Chrome and Firefox can block some DNS rebinding attacks from public websites, the risk remains high through websites hosted on the same private network or via malicious browser extensions.
