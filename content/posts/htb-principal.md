---
title: "HTB: Principal"
date: 2026-11-30
draft: false
tags: ["htb", "linux", "jwt", "cve-2026-29000", "pac4j", "ssh-certificate-authority", "hydra"]
cover:
  image: /images/htb-principal-cover.jpg
  alt: "A certificate of authorization being signed by a skeleton-key pen beside a forged golden ticket, phosphor green on black"
  relative: false
---

Principal. Linux, medium, retired. The chain in one line: JWT forgery CVE → unsecured SSH CA private key.

## Initial Access

Port 8080 has a website. Examining responses in Burp, it shows it is using pac4j-jwt version 6.0.3, which is vulnerable to CVE-2026-29000. This allows you to forge admin JWTs. Public PoCs for forgery available.

After getting admin access, there is a plaintext encryption key, and a user list. Hydra ssh with both reveals a working credential. Shell as user.

## Root

There is a public/private key pair called ca. This and other blatant clues from the box suggest this is a certificate authority key pair for signing ssh keys. You can generate a key pair, sign it with the (readable) ca private key, set the principal to root, and use it to ssh into the machine as root. Shell as root.

## New Information

SSH can use CAs to sign keys, which then can be used for authentication. If you get access to a CA private key, it can be used to sign any key and set the user (principal) for that key, and then that key can be used to ssh in as that user.
