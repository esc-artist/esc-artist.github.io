---
title: "HTB: Forge"
date: 2026-12-04
draft: false
tags: ["htb", "linux", "ssrf", "ftp", "sudo", "pdb"]
cover:
  image: /images/htb-forge-cover.jpg
  alt: "An anvil and hammer in a dark forge, a glowing circuit-traced key hanging above the anvil on a chain, phosphor green on black"
  relative: false
---

Forge. Linux, medium. The chain in one line: an image upload-by-URL feature that's an SSRF → a localhost-only admin subdomain reached by double URL-encoding the host past a blacklist → the admin announcements page handing over plaintext FTP credentials and a second, GET-based upload endpoint that accepts ftp:// → the FTP share read back through the front end, including a user flag and, once I remembered to look for hidden files, an SSH key in .ssh → user shell → a sudo Python script whose exception handler dropped into pdb → root.

I tried this box once before, a long time ago, and got almost nowhere — a missed subdomain, no initial access. This time the user flag fell in about twenty-two minutes. The box then sat there for most of the day looking harder than it was.

## The upload that fetches

Ports 22 and 80, with 21 filtered. The site on 80 lets you upload images two ways: a multipart file upload, or by URL. The URL option revealed itself as an SSRF quickly — the most obvious tell was having it fetch a file from my own machine and watching the request arrive from the server's IP, not mine.

Enumeration turned up a subdomain, admin.forge.htb. Visiting it directly gives a blank page saying only localhost access is allowed. SSRF-ing to 127.0.0.1, localhost, forge.htb, or admin.forge.htb returns "blacklisted," and the front-end fetcher only accepts http:// (maybe https) — not ftp. Double URL-encoding the host portion of the URL bypassed the blacklist filter. Anything uploaded this way tried to get rendered as an image, so I had to wget it instead of opening it — in which case it showed the contents.

## Announcements

The admin page has an /announcements endpoint that gave up two things: FTP credentials in plaintext, and the fact that the admin side has its own /upload endpoint, which takes the target URL in a GET request with the ?u= parameter — where the front-end page makes you POST. The announcement also said the admin upload supports ftp:// URLs.

So the request, sent through the front-end page, was the double-encoded admin host, /upload?u=ftp://user:pass@127.0.0.1/ — and the 127.0.0.1 in the ftp URL had to be double URL-encoded too. Wget-ing the returned link showed the contents: the listing of the FTP server.

A little weird, because you would think the backend page would also return a link. It did for http pages, but not for ftp.

## The files you can't see

The FTP share held user.txt — the user flag, readable without ever having a shell — and a snap directory full of empty directories. And that was apparently all.

I was stuck here for a minute, until I remembered that hidden files and directories don't show up by default. The .ssh directory was there the whole time; it just wasn't listed. Fetching .ssh/id_rsa through the same SSRF chain returned a private key, and the key SSH'd in as the user. Shell as user.

## pdb

Literally the first thing I checked was sudo -l. There was a sudo Python script in /opt that opened a port on localhost and let an admin run diagnostic commands — df, ps aux, and so on — depending on a number passed to it. If it hit an exception, it ran pdb. I didn't really know what pdb was, except that it presumably provided debugging information.

From one SSH shell I ran the sudo script. From another, I opened an nc connection to its port and deliberately passed a string where it expected a number, which should cause an exception. The connection hung — but on the first shell, there was a (Pdb) prompt. GTFObins' pdb entry made it sound like you could run Python code at that prompt. I tried printing something; it worked, it just ran my code. So I ran a Python reverse shell — I could probably have just imported os and gotten a shell in the same session, but whatever — and got a shell as root.

Root flag owned the same day the box was started. The two things that stopped me, across two attempts separated by weeks, were a subdomain I didn't enumerate the first time and a listing default I forgot about the second. Neither of them was the box being hard.
