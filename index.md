---
title: Home
layout: home
nav_order: 1
description: "A practical hacking knowledge base covering 90+ security topics"
---

# 300 Days of Hacking

This program is aimed at teaching young and aspiring hackers the skills they need to stand out in the pentesting community. Beginners are welcomed to fork and contribute to the community.

Use the search bar at the top (or press <kbd>K</kbd>) to jump to any topic. You can also filter the list below as you type.

## Featured Writeups

Original research, attack walkthroughs, and CTF solutions written along the way.

### Hardware and Fault Injection

- [Voltage Fault Injection With Faultier Hextree](Topic85/Fault%20Injection) — crowbar voltage glitching of a running CPU, searching glitch delay and pulse width to corrupt a check and reveal a hidden flag.

### Web and Application Security

- [How We Got Admin Tokens via Insecure PostMessage](Topic64/WriteUp/insecure-postmessage) — missing origin validation in cross-origin messaging, from discovery to proof of concept.
- [How I Stopped Everyone Without a Web Browser (Bots) From Accessing the CTF Web App](Topic31/CyberSocCTF/) — JA4 TLS fingerprinting with HAProxy and Django.
- [Flutter SSL Pinning Bypass Using Frida](Topic30/SSL_Bypass_Flutter) — finding the certificate-verification routine by function pattern matching.

### Cryptography

- [Padding Oracle Attack on AES CBC](Topic39/PaddingOracle/) — how the attack works, with a fresh implementation.
- [Breaking Repeating XOR Encryption Using Rust](Topic39/Break_XOR/) — recovering the key and plaintext from ciphertext alone.
- [UrchinSec CTF — RSA and Fermat's Factorization](Topic31/UrchinSec/) — three crypto challenges.
- [UrchinSec CTF 2024 — Knapsack and Shared-Factor RSA](Topic31/UrchinSec2024/) — two medium crypto challenges.

### Binary Exploitation and Reverse Engineering

- [ROP Challenge Walkthrough](Topic71/README.html) — two-stage exploit: leak libc, then call `system("/bin/sh")`.
- [pwn.college Advent of Pwn](Topic31/AdventOfPWN/) — writeups for the daily challenges.
- [Solving a Password Check With Z3](Topic31/CyberTalents/) — CyberTalents reverse-engineering challenge.

### AI Security

- [AI Evasion — Adversarial Images](Topic93/AI%20Evasion/README.html) — SPSA attack that makes MobileNet see a frog in a dog picture with 99.6% confidence.

### CTF Writeups

- [NahamCon CTF 2023](Topic31/NahamconCTF/)
- [DoH CTF — Qualifying Round](Topic31/DoHCTF/)
- [DoH CTF — CyberStarters Finals](Topic31/DoHCTF/Finals/)
- [CyberSOC Africa CTF — JA4 Bot Protection](Topic31/CyberSocCTF/) — from the challenge creator's side.
- [UrchinSec CTF](Topic31/UrchinSec/) and [UrchinSec CTF 2024](Topic31/UrchinSec2024/) — cryptography.
- [CyberTalents — Reverse Engineering With Z3](Topic31/CyberTalents/)
- [LFSR — Recovering the Register With Berlekamp–Massey](Topic39/LFSR/) — solve script.
- [XORXOR — Crypto Challenge](Topic31/Crypto1/) — solve script.
- [Authenticator — JWT Cracking and 6-Digit OTP Brute Force](Topic31/Authenticator/) — short notes.
- [Open Port With Authentication — Wordlist Brute Force](Topic31/Port_Brute/) — short notes.

#### pwn.college Advent of Pwn — Day by Day

- [Day 1](Topic31/AdventOfPWN/Day1/) — the Naughty-or-Nice list, byte by byte.
- [Day 2](Topic31/AdventOfPWN/Day2/)
- [Day 3](Topic31/AdventOfPWN/Day3/) — shell script and process niceness.
- [Day 4](Topic31/AdventOfPWN/Day4/) — eBPF.
- [Day 5](Topic31/AdventOfPWN/Day5/) — seccomp sandbox.
- [Day 6](Topic31/AdventOfPWN/Day6/) — blockchain.
- [Day 7](Topic31/AdventOfPWN/Day7/) — decoding a layered payload.
- [Day 8](Topic31/AdventOfPWN/Day8/)
- [Day 9](Topic31/AdventOfPWN/Day9/) — MMIO loader.
- [Day 10](Topic31/AdventOfPWN/Day10/) — seccomp syscall restriction.
- [Day 12](Topic31/AdventOfPWN/Day12/) — automated solving with angr.

## Topics and Vulnerabilities

<input
  type="text"
  id="topic-filter"
  placeholder="Filter topics… (e.g. android, kernel, crypto)"
  aria-label="Filter topics"
  style="width:100%;padding:10px 14px;margin:14px 0;font-size:1rem;border:1px solid #ccc;border-radius:6px;box-sizing:border-box;" />

<div id="topic-list" markdown="1">

- [Git and GitHub](Day1/README.md)
- [Shells](Day2/README.md)
- [Understanding HTTP](Day3/README.md)
- [Linux Privilege Escalation](Day4/README.md)
- [Pivoting](Day5/README.md)
- [Malware](Day6/README.md)
- [OSINT](Day7/README.md)
- [Linux Internals](Day8/README.md)
- [Windows Internals](Day9/README.md)
- [Encryption](Day10/README.md)
- [Tracking Mobile Phone From Personal Laptop](Day11/README.md)
- [Android Internals](Day12/README.md)
- [Networking](Day13/README.md)
- [Active Directory](Topic14/README.md)
- [Firewall Evasion](Topic15/README.md)
- [Blockchain](Topic16/README.md)
- [Smart Contracts](Topic17/README.md)
- [Wireless](Topic18/README.md)
- [ARP](Topic19/README.md)
- [Process Injection](Topic20/README.md)
- [VPN](Topic21/README.md)
- [CORS](Topic22/README.md)
- [Android Debug Shell](Topic23/README.md)
- [Containerization](Topic24/README.md)
- [EDR Evasion](Topic25/README.md)
- [Assembly Language](Topic26/README.md)
- [PowerShell](Topic27/README.md)
- [Windows and Networking](Topic28/README.md)
- [Reverse Engineering](Topic29/README.md)
- [Android Hacking](Topic30/README.md)
- [CTF (Capture The Flag)](Topic31/README.md)
- [Same-Origin Policy and CORS](Topic32/README.md)
- [Security Research](Topic33/README.md)
- [Side Channel Attacks](Topic34/README.md)
- [RTOS (Real-Time Operating System)](Topic35/README.md)
- [Threads and Processes](Topic36/README.md)
- [WebSockets, SSE, Long Polling](Topic37/README.md)
- [DevSecOps](Topic38/README.md)
- [Cryptography](Topic39/README.md)
- [AWS Cloud Pentesting](Topic40/README.md)
- [Malware Development](Topic41/README.md)
- [Exploit Development](Topic42/README.md)
- [Network Security](Topic43/README.md)
- [UAC Bypass](Topic44/README.md)
- [Windows Privilege Escalation](Topic45/README.md)
- [Prototype Pollution](Topic46/README.md)
- [Windows Authentication](Topic47/README.md)
- [OAuth 2.0](Topic48/README.md)
- [GraphQL](Topic49/README.md)
- [Arduino Rubber Ducky / BadUSB](Topic50/README.md)
- [Shodan Dorking](Topic51/README.md)
- [Microservices Security](Topic52/README.md)
- [HTTP Request Smuggling](Topic53/README.md)
- [Web Server in Assembly](Topic54/README.md)
- [GDB](Topic55/README.md)
- [Kubernetes](Topic56/README.md)
- [CVE Analysis](Topic57/README.md)
- [XSS in React](Topic58/README.md)
- [Red Teaming (Windows)](Topic59/README.md)
- [Azure Cloud Pentesting](Topic62/README.md)
- [Google Cloud Pentesting](Topic63/README.md)
- [Web Attacks](Topic64/README.md)
- [Nginx Misconfigurations](Topic65/README.md)
- [Certificates and PKI](Topic67/README.md)
- [NoSQL Injection](Topic68/README.md)
- [Frontend Vulnerabilities](Topic69/README.md)
- [DNS Spoofing](Topic70/README.md)
- [ROP (Return-Oriented Programming)](Topic71/README.md)
- [Heap Exploitation](Topic72/README.md)
- [Embedded Systems](Topic73/README.md)
- [Memory Paging and Virtual Memory](Topic74/README.md)
- [WinDbg](Topic76/README.md)
- [Linux Kernel Exploitation](Topic77/README.md)
- [Windows Injection and Hijacking](Topic78/README.md)
- [ARM64 Assembly](Topic79/README.md)
- [Desktop Application Security](Topic80/README.md)
- [macOS IPC — Mach IPC](Topic81/README.md)
- [LLDB](Topic82/README.md)
- [Rust](Topic83/README.md)
- [Bluetooth Security](Topic84/README.md)
- [Fault Injection](Topic85/README.md)
- [SageMath for Cryptography](Topic86/README.md)
- [Miscellaneous Security Concepts](Topic87/README.md)
- [Hardware Hacking](Topic88/README.md)
- [VHDL for Hardware Security](Topic89/README.md)
- [Firmware and UEFI Security](Topic90/README.md)
- [Format String Vulnerabilities](Topic91/README.md)
- [UEFI Internals and Debugging](Topic92/README.md)
- [AI Red Teaming](Topic93/README.md)

</div>

<p id="topic-count" style="margin-top:8px;color:#666;font-size:0.9rem;"></p>

<script>
(function () {
  var input = document.getElementById('topic-filter');
  var list  = document.getElementById('topic-list');
  var count = document.getElementById('topic-count');
  if (!input || !list) return;

  var items = list.querySelectorAll('li');
  var total = items.length;

  function update() {
    var q = input.value.trim().toLowerCase();
    var shown = 0;
    items.forEach(function (li) {
      var match = !q || li.textContent.toLowerCase().indexOf(q) !== -1;
      li.style.display = match ? '' : 'none';
      if (match) shown++;
    });
    count.textContent = q
      ? 'Showing ' + shown + ' of ' + total + ' topics'
      : total + ' topics';
  }

  input.addEventListener('input', update);
  update();
})();
</script>
