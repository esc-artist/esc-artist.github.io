---
title: "HTB: DarkTrust"
date: 2026-12-22
draft: false
tags: ["htb", "windows", "iis", "rdp", "privesc"]
cover:
  image: /images/htb-darktrust-cover.jpg
  alt: "A glowing circuit-traced beehive hovering over dark server racks, phosphor green on black"
  relative: false
---

DarkTrust. Windows, medium. The chain in one line: nothing on the website at all → NemesIIS for a shell as svc_web → an encrypted password for the user sarah in a WinSCP.ini file → a shell as sarah, whose Remote Desktop session is not a GUI but a command prompt and SConfig → CVE-2026-81963, first as an arbitrary file write as SYSTEM that I couldn't convert into anything, then via a second PoC for the same CVE that simply adds a user to Administrators → sarah in Administrators → shell as Administrator.

This one took nine days, on and off. Rough, man.

## Initial access

There was nothing on the website. I used NemesIIS to get a shell as svc_web — and it took forever to find it. That was the first long stall of the box: a bare surface, and the way in was a recent exploit I had to go looking for rather than anything the box hands you.

In a WinSCP.ini file there was an encrypted password for the user "sarah." Decrypted, it gave a shell as sarah, a Remote Desktop User.

## Sarah

Remote Desktop wasn't a GUI. It was just a command prompt and SConfig. So the session I had was a shell in a box that looks like a server console, and from there I eventually found CVE-2026-81963.

The first PoC I used for it, TrustedHive, gave me an arbitrary file write as SYSTEM — though not an overwrite. Arbitrary file write, no overwrite, running as SYSTEM sounds like it should be convertible into code execution, and I tried many things to get a DLL hijack or something out of it. I couldn't find anything. That was the second long stall: holding a SYSTEM primitive that wouldn't turn into a shell.

## TrustedDpx

There was another PoC for the same CVE, called TrustedDpx. I avoided it for a while, mostly because it involved transferring a 1.1GB file to the machine, which would be slow and noisy.

After no luck with the arbitrary file write for a while, I caved, transferred the file, and tried TrustedDpx, which adds a desired user to Administrators. I wasn't really expecting it to work, but it did. It added sarah to Administrators.

Shell as an Administrator. Root flag owned.

## Summary

I understand why this box was user-rated on the easier side of medium — it just relied on a couple PoCs. But boxes like this are often, at least for me, the ones that take the longest. The trick isn't something internal to the box, requiring clever thinking. On the contrary, it relies primarily on research and cataloging CVEs. That is, it is the kind of box where the challenge is FINDING the exploit(s), not the exploitation itself.
