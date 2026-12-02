---
title: Reviewing HTB Cracking Passwords with Hashcat
date: 2026-11-30 18:00:00 -0500
categories: [Reviews on HTB, Password Cracking]
tags: [Hashcat, HTB ]
description: My thoughts on Hack The Box's Hashcat module.
image:
  path: /assets/img/Reviews_on_HTB/11302026_hashcat_logo.png
  alt: 
---


## My Thoughts
In comparison to other modules offered by HTB, I'd go on to say this offers a great amount of useful knowledge for not only Hashcat but hash cracking overall. The module covers the use of Hashcat is various scenarios such as the possible attack methods, flags and hash modes used, cracking salted hashes, and even cracking password protected files. Inherently, you also get the bonus of learning about different hash algorithms, from identifying them via their format to how you go about encountering them during a penetration test. Least of all, you get the addition of learning the importance of wordlists used in penetration tests and get actual experience using Hashcat in a semi-realistic setting. Please note that links the majority of tools and resources used in the module can be found below under the $Additional Resources$ section.

HTB Academy Cracking Passwords with Hashcat: <https://academy.hackthebox.com/app/module/20>
![HTB ACADEMY IMAGE](assets/img/Reviews_on_HTB/11302026_Cracking_passwords_with_Hashcat_image.png)

## Identifying Hashes
Without looking at a hash, the first tip in identifying a hash is simply adding context. Knowing the origination of a hash can eliminate errors and save time in identifying the hashing algorithm used against the original cleartext. For example, say you grab a set of hashes from a SAM database `jdoe:1001:aad3b435b51404eeaad3b435b51404ee:7facdc498ed1680c4fd1448319a8c04f:::` or outputted hashes for NetNTLM from Responder `jdoe::CORP:1122334455667788:9F0A2B7C4D1E5F6A8B3C2D1E0F9A8B7C:0101000000000000C0653150DE09D20100B4D9...0000000000`. Both appear to be almost the same with slight differences that some may miss. Nonetheless, `hashid` is introduced within the module; a tool utilized to identify the hash algorithm of any given hash, assuming it is supported. Referring to the shell below, we see hashid and Hashcat used against both found hashes. Notice how the 1st hash does not use the entire string whilst the 2nd hash does. This is due to the SAM record holding more than just the hash where as the NetNTLMv2 string is the hash itself. Once the we gather the possible algorithms used create the hash, we can search the hash mode for Hashcat and run it against the hash.    

```bash
hashid 7facdc498ed1680c4fd1448319a8c04f
Analyzing '7facdc498ed1680c4fd1448319a8c04f'
[+] MD2 
[+] MD5 
[+] MD4 
[+] Double MD5 
[+] LM 
[+] RIPEMD-128 
[+] Haval-128 
[+] Tiger-128 
[+] Skein-256(128) 
[+] Skein-512(128) 
[+] Lotus Notes/Domino 5 
[+] Skype 
[+] Snefru-128 
[+] NTLM 
[+] Domain Cached Credentials 
[+] Domain Cached Credentials 2 
[+] DNSSEC(NSEC3) 
[+] RAdmin v2.x 

hashcat -a 0 -m 1000 7facdc498ed1680c4fd1448319a8c04f wordlist.txt
```

```bash
hashid jdoe::CORP:1122334455667788:9F0A2B7C4D1E5F6A8B3C2D1E0F9A8B7C:0101000000000000C0653150DE09D20100B4D9...0000000000
Analyzing 'jdoe::CORP:1122334455667788:9F0A2B7C4D1E5F6A8B3C2D1E0F9A8B7C:0101000000000000C0653150DE09D20100B4D9...0000000000'
[+] NetNTLMv2 

hashcat -a 0 -m 5600 jdoe::CORP:1122334455667788:9F0A2B7C4D1E5F6A8B3C2D1E0F9A8B7C:0101000000000000C0653150DE09D20100B4D9...0000000000 wordlist.txt
```

## Wordlists
Without going to into detail, the module provides a few resources on different wordlists a penetration tester can use when cracking hashes or even passwords for that matter. Whilst it does rely heavily on the use of the rockyou.txt for its exercises, it does a great job on going over creating modified or custom versions of wordlist by utilizing `rules` in Hashcat.

If you'd like to learn more about rules used by Hashcat, checkout the following links:

NSA Rules: <https://github.com/NSAKEY/nsa-rules>

HackLikeALegend Rules: <https://github.com/sparcflow/HackLikeALegend/blob/master/old/chap3/corporate.rule>

Praetorian Rules: <https://github.com/praetorian-inc/Hob0Rules>

## Hashcat Attack Modes
Similar to creating customized wordlist, one can use mask prefixes and suffixes to create suspected password formats. Say you know a the password in clear text ends a 4 digit number between 2000-2019. You can then do `hashcat -a 6 -m 0 myhash.txt -1 01 '20?1?d' wordlist.txt`; where we use attack mode 6; hybrid attack: wordlist + mask. 
If you'd like to do the opposite where you know the beginning of the password starts with a 4 digit number between 2000-2019, you can use `hashcat -a 7 -m 0 myhash.txt -1 01 '20?1?d' wordlist.txt`, where attack mode 7; hybrid attack: mask + wordlist. 

Other attack modes mentioned within the module include 0 for dictionary attacks, 1 for combination attacks, and 3 for brute forcing or mask attack. If you'd like to learn more about the attack modes and their uses, checkout the following links. 

Hashcat Official Documentation: <https://hashcat.net/wiki/doku.php?id=hashcat>

Cheat Sheet: <https://www.blackhillsinfosec.com/uploads/media/wp-content/2025/08/CheetSheet_Hashcat.pdf>

## Additional Resources
Txt files with commonly used passwords: <https://github.com/danielmiessler/SecLists>

Hashcat mask attack flags: <https://hashcat.net/wiki/doku.php?id=mask_attack>

Haschat hash converter: <https://hashcat.net/cap2hashcat/>

Crunch, wordlist generator: <https://sourceforge.net/projects/crunch-wordlist/>

CUPP, customized wordlist tool: <https://github.com/Mebus/cupp>

KWPROCESSOR, wordlist generator for keyboard walks: <https://github.com/hashcat/kwprocessor>

Princeprocessor, wordlist generator using the PRINCE algorithm: <https://github.com/hashcat/princeprocessor/releases>

JohnTheRipper: <https://github.com/openwall/john/tree/bleeding-jumbo/src>

office2john, hash cracker for password protected MS Office documents: <https://raw.githubusercontent.com/magnumripper/JohnTheRipper/bleeding-jumbo/run/office2john.py>

zip2john, hash cracker for password protected zip files: <https://github.com/openwall/john/blob/bleeding-jumbo/src/zip2john.c>

keepass2john, hash cracker for password protected KeePass files: <https://github.com/openwall/john/blob/bleeding-jumbo/src/keepass2john.c>

pdf2john, hash cracker for password protected PDF files: <https://github.com/benjamin-awd/pdf2john>

hcxtools, git repo with various Hashcat utilities: <https://github.com/ZerBea/hcxtools.git>
