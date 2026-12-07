---
title: "HTB: Overwatch"
date: 2026-12-07
draft: false
tags: ["htb", "windows", "smb", "mssql", "dns", "soap"]
cover:
  image: /images/htb-overwatch-cover.jpg
  alt: "A glowing circuit-traced eye hovering over dark server racks, phosphor green on black"
  relative: false
---

Overwatch. Windows, medium. The chain in one line: null SMB auth → a custom .NET exe in the share whose decompilation hands over hardcoded MSSQL credentials → a linked server that won't connect, taken over by adding a DNS entry for it → a plaintext password captured off the connection, which works for a second user → shell as user → the same exe's SOAP service, whose KillProcess action concatenates input straight into a PowerShell command → injection → shell as Administrator.

Very satisfying, interesting, well-designed box. Both initial access and privesc relied on a single service whose exe was available over SMB.

## A methodology note

After spending a while getting nowhere, and noticing my process on other boxes, I made a hypothesis about my methodology in general. I tend to work cyclically, testing all attack surfaces at a shallow level, then going around again a little deeper, then again a little deeper. The issue with this is that, while it catches low-hanging fruit, it takes forever to fully exhaust an attack surface, or at least get deep enough where you find difficult vulnerabilities. So I decided to try, after an initial shallow pass, to go very deep — or as deep as possible — on the most likely attack surface, then the next most likely, etc. It appears to have worked. Although it could be coincidence. I should continue testing this methodology.[^1]

## Initial access

Null SMB auth. In the share there was a custom-looking exe, overwatch.exe, along with a .pdb (debugger file) and some XML. Decompiling the exe with dnSpy immediately revealed plaintext, hardcoded creds for user sqlsvc.

MSSQL was running on port 6520, which is uncommon. I accessed MSSQL with sqlsvc's creds. Enumeration showed a linked server, SQL07 — but no matter what I tried, it appeared to not be able to connect to it.

Eventually I started playing around with adding DNS entries, in service of a relay of some sort. I had the idea of adding a DNS entry for the SQL07 server pointing at my machine, connecting to it from the initial SQL server, then relaying the auth back to the initial server. I tried this. As it turned out, relay was unnecessary — a password came in plaintext. I tried the password with another user, sqlmgmt, and it worked. sqlmgmt was a Remote Management User. Shell as user.

## Root

One of the XML files for overwatch.exe, in the SMB share, referenced the service endpoint http://overwatch.htb:8000. Tunneling to it, it was a basic site for a service that linked to some WSDL files. I didn't have permission to use sc.exe. I wanted to convert the WSDL to the appropriate XML requests, so I downloaded SoapUI on my Mac, which did so instantly — I couldn't get it to work on my Kali VM.

One of the actions that could be requested was KillProcess. Looking back at the decompiled source for overwatch.exe, it appeared that this concatenated a user-supplied process name to the PowerShell command "Stop-Process". Paths in the XML files earlier, and the fact that I couldn't access or find the service, suggested that it was running as an Administrator.

For the process name, I tried using a semicolon (tested with ping first), followed by another semicolon and a comment char (#). It worked. I uploaded a shell and used the injection to execute it. Shell as Administrator.

## New information

**MSSQL linked servers.** In MSSQL, a SQL server can be linked to another SQL server. Identify linked servers:

```
EXEC sp_linkedservers;
```

or,

```
SELECT * FROM sys.servers;
```

Execute commands on a linked server:

```
EXEC ('SELECT @@version') AT [linked server name];
```

**DNS abuse.** In general, when you have limited capabilities as a domain user, it is good to think about what you CAN do. In this case, one of those things was adding DNS entries. If an internal host you attempt connection with isn't responding, you could try to take its place by adding a DNS entry. In the case of this lab, this was a linked MSSQL server.

**SOAP / WSDL testing.** WSDL (Web Service Description Language) files specify how a client is to interact with a SOAP (XML) service. A good tool for converting a WSDL file into the appropriate XML request format is SoapUI. I couldn't get it to work on my Kali VM, so I used my Mac. SoapUI also lets you send and receive requests — I tunneled it using the Mac.

[^1]: Having done many boxes since this one, my thoughts on methodology have changed. It is true that I used to work cyclically. What I have found tends to work, since completing this box, is relying heavily on intuition in terms of what vector to spend time attacking. Time and time again I have found that my intuition is correct, and rather than enumerating an entire box to exhaustion, it saves a considerable amount of time to listen to what the box is telling me, and follow those leads. This is more or less analogous to what I described here as "going very deep on the most likely attack surface."
