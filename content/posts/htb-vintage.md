---
title: "HTB: Vintage"
date: 2026-12-03
draft: false
tags: ["htb", "windows", "active-directory", "kerberos", "gmsa", "kerberoasting", "dpapi", "rbcd", "bloodhound"]
cover:
  image: /images/htb-vintage-cover.jpg
  alt: "A three-headed dog guarding the door of an old wine cellar, one bottle on the rack bearing a glowing service ticket, phosphor green on black"
  relative: false
---

Vintage. Windows, hard. The chain in one line: given creds → a pre-Windows 2000 computer account whose password is its own name → ReadGMSA over a gMSA → GenericWrite over ServiceManagers → GenericAll over three service accounts → a targeted Kerberoast that only worked after un-disabling the account → a password spray → user shell → DPAPI decryption → a group that looked like it did nothing → an RBCD edge that only showed up in a BloodHound path query → domain admin.

I started this box on November 27 and rooted it on December 3, but most of that gap wasn't the box. A couple of hours in, it was obvious the box ran on Kerberos, so I stopped and did the HTB Academy Kerberos Attacks module first — all of it — and came back. The on-box time ended up being low. Almost every step in the chain is a standard technique. The difficulty was traversal, and two links in the chain that lied about what they were.

## Starting position

I was given creds for the user p.rosa. That allowed enumeration, but it became clear quickly that NTLM wasn't supported — only Kerberos. I could list SMB shares, but they were just the defaults.

In BloodHound I saw a computer account, FS01$, that was a member of the Windows pre-2k compatible access group. Accounts like that have a known default: I tried the lowercase version of the username, without the $, as its password, and it worked.

## The gMSA chain

FS01$ had ReadGMSA over gMSA01$. The gMSA in turn had GenericWrite over the ServiceManagers group, which had GenericAll over three service accounts: svc_sql, svc_ldap, and svc_ark. None of them had SPNs.

I was stuck here for a while. GenericAll over service accounts with no SPNs doesn't hand you anything directly.

## The account that was off

Eventually I tried targeted Kerberoasting all three of them. I got hashes for svc_ldap and svc_ark — both uncrackable — but nothing for svc_sql. Silence from exactly one of the three.

Playing around with different tools, I saw why: svc_sql was a disabled account. Disabled accounts don't answer a roast the way enabled ones do. I used bloodyAD to remove the disabled flag, targeted Kerberoasted it again, and this time got a hash — and this one cracked.

I sprayed the password with kerbrute, and it worked for c.neri, a member of Remote Management Users. Shell as user.

## DPAPI

The box had heavy AV. I couldn't get WinPEAS or most other tools to run, so the DPAPI hunt was manual — I found the keys and credentials by looking. I decrypted the creds with impacket's dpapi.py, and they revealed another user: c.neri_adm.

c.neri_adm was in Remote Desktop Users, but RDP wasn't running, not even internally. I couldn't find a way to move laterally to that user from my shell, mostly because of the AV restrictions.

## The group that looked inert

c.neri_adm was a member of a group called DelegatedAdmins. As far as I could tell, the group couldn't do anything. I did have GenericWrite over it, so I added my c.neri user — the one with the shell — to the group, to see what permissions it gave me. Nothing. As far as every inventory view was concerned, the group was decorative.

Eventually I ran a BloodHound path query between c.neri_adm and Administrator, and an edge called AllowedToAct popped up. It had never appeared in the group membership or DC stats views. The edge meant members of DelegatedAdmins could use RBCD — resource-based constrained delegation — to impersonate users to the DC.

## RBCD

I added FS01$ — the only account I controlled that had an SPN — to DelegatedAdmins, and performed the RBCD attack with impacket's getST.py.

First attempt failed: I tried to impersonate Administrator, who, as I found out when I tried pass-the-ticket with psexec.py, apparently couldn't log on remotely. So I impersonated l.bianchi_adm instead, a domain admin. psexec got further with that ticket but hung on the last step, executing the payload — AV, probably.

So I stopped trying to get a shell the normal way and executed single commands with nxc, passing the ticket. That worked. I uploaded nc.exe to the machine, then ran a second command to execute it with the -e flag.

Shell as domain admin.

## What the box actually was

No step in this chain is exotic. Pre-2k account defaults, gMSA reads, targeted Kerberoasting, DPAPI, RBCD — all standard. What made it a hard box was that two of the links misreported themselves: an account that looked useless because it was disabled — a disabled account can't be targeted Kerberoasted — and a group that looked inert because its one important edge only renders in a path query, not in any list of what the group can do. The box wasn't hiding techniques. It was hiding the connections between them.
