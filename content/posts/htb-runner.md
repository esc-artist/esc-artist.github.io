---
title: "HTB: Runner"
date: 2027-01-01
draft: false
tags: ["htb", "linux", "teamcity", "docker", "portainer", "privesc"]
cover:
  image: /images/htb-runner-cover.jpg
  alt: "Wireframe shipping containers in phosphor green on black, one open around an exposed hard disk platter being read by a beam of light, files and a key rising from the disk"
  relative: false
---

Runner. Linux, medium. The chain in one line: a subdomain that wasn't in my wordlist → TeamCity vulnerable to CVE-2023-42793 → a shell as tcuser in a container → hashes and an SSH key out of TeamCity's guts → a shell as john on the host → an internal Portainer instance where matthew's creds worked but weren't admin → a container with CAP_MKNOD → debugfs against a device node for the host's disk → arbitrary file read → /root/root.txt, no root shell required.

I'd actually been on this box once before and only ever got user. The root half is the part that never fell. It fell this time.

## Recon

Ports 22, 80, and 8000 open. The website on 80 was a template site, static. Port 8000 was some API with, as far as I could tell, only two endpoints, /health and /version, both of which just returned plaintext.

I fuzzed for subdomains on 80 and got nothing. I was stuck for a minute, until, out of a hunch, I remembered that the subdomain "teamcity" wasn't in my wordlist, which had burned me in the past. I added teamcity.runner.htb to my hosts file, and lo and behold, there was a TeamCity instance. Score.

## TeamCity

It was vulnerable to CVE-2023-42793, which got me a shell as "tcuser" in a container.

Inside, I found an HSQL instance that had a couple of password hashes, for users "john" and "matthew". Only matthew's cracked. When I tried to SSH into the host with those creds, it didn't work. I tried spraying it with many, many username variants — still no access.

Eventually I found an SSH key in one of the TeamCity configuration directories, and was able to use it to SSH into the host as john. User flag.

## Portainer

There were several ports listening internally on the host, including port 9000, which was a Portainer.io instance. I tunneled to it and tried matthew's creds. They worked.

Unfortunately, while I could create new containers in the environment, matthew wasn't an admin, so I couldn't figure out how to either a) map the host filesystem into a created container, or b) create a privileged container. Those are the two obvious doors, and both were locked.

## Root

I decided to create a container anyway and poke around, using the teamcity image. I checked the capabilities, and most were useless for container breakout — except CAP_MKNOD, which I remembered could be used to read the host filesystem.

In the past, when I've used this technique, I've created the device file and then grepped it — the file contains the entire contents of the host filesystem, which is a lot of data to grep through, and the last time I did it (on this very box, the first time around) I desperately grepped it for SSH keys and tried them all. None of them worked.

HackTricks had a different breakout using CAP_MKNOD, which I tried, with no success. But I noticed that the HackTricks method used `debugfs -R 'cat <file>' <sda_file>` to read files from the host filesystem object. I tried that against the object I had created, and I was able to read files *by name* instead of grepping. Night and day.

I read /root/.ssh/id_rsa and /etc/shadow. Unfortunately, SSH wouldn't let me in as root even with the private key — root login must be disabled — and I didn't want to bother cracking the hash in /etc/shadow. So I settled for the arbitrary file read and read /root/root.txt.

Flag obtained. No shell. Didn't need one.

## Summary

After rooting it, I checked the published writeups out of curiosity. The documented paths go through Portainer's bind-mount volume feature, or through CVE-2024-21626 in runc. Nobody I can find did it the mknod + debugfs way. As far as I can tell, this root was unintended — a door the box didn't know it had.

The other thing this box did: it replaced a bad note with a good one. My notebook only had the grep-the-whole-disk version of the mknod technique. Now it has the debugfs version, which is immensely more useful. The flag gets spent. The snippet stays.
