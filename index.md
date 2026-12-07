---
title: Home
layout: home
nav_order: 1
description: "A practical hacking knowledge base covering 90+ security topics"
---

<style>
.hp{--ink:#0f172a;--mute:#5b6577;--line:#e3e7ee;--soft:#f6f8fb;--acc:#16a34a;--acc-d:#15803d;}
.hp-hero{background:linear-gradient(135deg,#0b1220 0%,#132238 60%,#0f3a2e 100%);color:#e8eef7;border-radius:14px;padding:38px 32px;margin:4px 0 28px;}
.hp-kicker{font-family:SFMono-Regular,Menlo,Consolas,monospace;font-size:.8rem;letter-spacing:.08em;color:#4ade80;margin:0 0 10px;}
.hp-hero h1{color:#fff;font-size:2.3rem;line-height:1.15;margin:0 0 12px;font-weight:700;}
.hp-hero p.hp-lead{color:#c5d0e0;font-size:1.05rem;max-width:46rem;margin:0 0 22px;}
.hp-stats{display:flex;flex-wrap:wrap;gap:26px;margin:0 0 24px;}
.hp-stat b{display:block;font-size:1.6rem;color:#fff;line-height:1.1;}
.hp-stat span{font-size:.8rem;color:#9fb0c7;text-transform:uppercase;letter-spacing:.06em;}
.hp-btns{display:flex;flex-wrap:wrap;gap:10px;}
.hp-btn{display:inline-block;padding:9px 16px;border-radius:8px;font-weight:600;font-size:.9rem;text-decoration:none!important;border:1px solid rgba(255,255,255,.28);color:#fff!important;background:transparent;}
.hp-btn:hover{background:rgba(255,255,255,.1);}
.hp-btn.hp-primary{background:#22c55e;border-color:#22c55e;color:#06210f!important;}
.hp-btn.hp-primary:hover{background:#4ade80;}
.hp-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:14px;margin:14px 0 8px;}
.hp-card{display:block;border:1px solid var(--line);border-radius:12px;padding:16px 16px 14px;background:#fff;text-decoration:none!important;color:var(--ink)!important;transition:transform .12s ease,box-shadow .12s ease,border-color .12s ease;}
.hp-card:hover{transform:translateY(-2px);box-shadow:0 8px 22px rgba(15,23,42,.09);border-color:#b9c4d4;}
.hp-tag{display:inline-block;font-size:.68rem;font-weight:700;letter-spacing:.07em;text-transform:uppercase;color:var(--acc-d);background:#e9f8ee;border-radius:999px;padding:2px 9px;margin-bottom:9px;}
.hp-card strong{display:block;font-size:1rem;line-height:1.3;margin-bottom:6px;}
.hp-card span.hp-desc{display:block;font-size:.86rem;color:var(--mute);line-height:1.45;}
.hp-grid.hp-small{grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:10px;}
.hp-small .hp-card{padding:12px 14px;}
.hp-small .hp-card strong{font-size:.93rem;margin-bottom:3px;}
.hp-pills{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0 6px;}
.hp-pill{display:inline-block;border:1px solid var(--line);border-radius:999px;padding:5px 12px;font-size:.84rem;background:var(--soft);color:var(--ink)!important;text-decoration:none!important;}
.hp-pill:hover{border-color:var(--acc);background:#e9f8ee;}
.hp-pill em{font-style:normal;color:var(--mute);}
.hp-sub{color:var(--mute);margin:2px 0 0;}
.hp-h3{font-size:1rem;font-weight:700;margin:22px 0 0;color:var(--ink);}
#topic-filter{width:100%;padding:11px 14px;margin:14px 0 10px;font-size:1rem;border:1px solid #cbd3df;border-radius:10px;box-sizing:border-box;background:#fff;color:var(--ink);}
#topic-filter:focus{outline:2px solid #86efac;border-color:var(--acc);}
.hp-chips{display:flex;flex-wrap:wrap;gap:7px;margin:0 0 6px;}
.hp-chip{border:1px solid var(--line);background:#fff;color:var(--ink);border-radius:999px;padding:5px 12px;font-size:.82rem;cursor:pointer;font-family:inherit;}
.hp-chip:hover{border-color:#b9c4d4;}
.hp-chip[aria-pressed="true"]{background:var(--ink);border-color:var(--ink);color:#fff;}
.hp-topics{display:grid;grid-template-columns:repeat(auto-fill,minmax(250px,1fr));gap:8px;margin:12px 0 4px;}
.hp-topic{display:flex;align-items:center;gap:10px;border:1px solid var(--line);border-radius:10px;padding:9px 12px;background:#fff;text-decoration:none!important;color:var(--ink)!important;font-size:.92rem;line-height:1.3;}
.hp-topic:hover{border-color:var(--acc);background:#f4fbf6;}
.hp-num{flex:none;font-family:SFMono-Regular,Menlo,Consolas,monospace;font-size:.72rem;color:var(--mute);background:var(--soft);border-radius:6px;padding:2px 6px;min-width:2.1em;text-align:center;}
.hp-tt{flex:1;}
.hp-dot{flex:none;width:8px;height:8px;border-radius:50%;background:#cbd3df;}
.hp-dot.beginner{background:#22c55e;}.hp-dot.intermediate{background:#f59e0b;}.hp-dot.advanced{background:#ef4444;}
.hp-legend{display:flex;flex-wrap:wrap;gap:16px;font-size:.8rem;color:var(--mute);margin:8px 0 0;align-items:center;}
.hp-legend span{display:inline-flex;align-items:center;gap:6px;}
#topic-count{color:var(--mute);font-size:.86rem;margin:0;}
@media (max-width:600px){.hp-hero{padding:26px 18px;}.hp-hero h1{font-size:1.75rem;}.hp-stats{gap:18px;}}
</style>

<div class="hp">
<div class="hp-hero">
<p class="hp-kicker">$ ./learn --offensive-security</p>
<h1>300 Days of Hacking</h1>
<p class="hp-lead">A practical hacking knowledge base for young and aspiring hackers who want to stand out in the pentesting community. Beginners are welcome to fork and contribute.</p>
<div class="hp-stats">
<div class="hp-stat"><b>89</b><span>Topics</span></div>
<div class="hp-stat"><b>29</b><span>Writeups</span></div>
<div class="hp-stat"><b>11</b><span>Areas</span></div>
</div>
<div class="hp-btns">
<a class="hp-btn hp-primary" href="#topics-and-vulnerabilities">Browse topics</a>
<a class="hp-btn" href="#featured-writeups">Read writeups</a>
<a class="hp-btn" href="https://github.com/proflamyt/300days-of-hacking">Contribute on GitHub</a>
</div>
</div>
</div>

## Featured Writeups

<div class="hp">
<p class="hp-sub">Original research and attack walkthroughs written along the way.</p>
<div class="hp-grid">
<a class="hp-card" href="Topic85/Fault%20Injection"><span class="hp-tag">Hardware</span><strong>Voltage Fault Injection With Faultier Hextree</strong><span class="hp-desc">Crowbar voltage glitching of a running CPU, searching glitch delay and pulse width to corrupt a check and reveal a hidden flag.</span></a>
<a class="hp-card" href="Topic64/WriteUp/insecure-postmessage"><span class="hp-tag">Web</span><strong>How We Got Admin Tokens via Insecure PostMessage</strong><span class="hp-desc">Missing origin validation in cross-origin messaging, from discovery to proof of concept.</span></a>
<a class="hp-card" href="Topic31/CyberSocCTF/"><span class="hp-tag">Web</span><strong>Stopping Bots With JA4 TLS Fingerprinting</strong><span class="hp-desc">How I stopped everyone without a web browser from reaching a CTF web app, using HAProxy and Django.</span></a>
<a class="hp-card" href="Topic30/SSL_Bypass_Flutter"><span class="hp-tag">Mobile</span><strong>Flutter SSL Pinning Bypass Using Frida</strong><span class="hp-desc">Finding the certificate-verification routine by function pattern matching.</span></a>
<a class="hp-card" href="Topic93/AI%20Evasion/README.html"><span class="hp-tag">AI</span><strong>AI Evasion: Adversarial Images</strong><span class="hp-desc">An SPSA attack that makes MobileNet see a frog in a dog picture with 99.6% confidence.</span></a>
<a class="hp-card" href="Topic39/PaddingOracle/"><span class="hp-tag">Crypto</span><strong>Padding Oracle Attack on AES CBC</strong><span class="hp-desc">How the attack works, with a fresh implementation.</span></a>
<a class="hp-card" href="Topic39/Break_XOR/"><span class="hp-tag">Crypto</span><strong>Breaking Repeating XOR Encryption Using Rust</strong><span class="hp-desc">Recovering the key and the plaintext from ciphertext alone.</span></a>
<a class="hp-card" href="Topic71/README.html"><span class="hp-tag">Pwn</span><strong>ROP Challenge Walkthrough</strong><span class="hp-desc">A two-stage exploit: leak libc, then call system(&quot;/bin/sh&quot;).</span></a>
</div>
</div>

## CTF Writeups

<div class="hp">
<p class="hp-sub">Solutions that focus on the approach and the thought process, not just the flag.</p>
<div class="hp-grid hp-small">
<a class="hp-card" href="Topic31/NahamconCTF/"><strong>NahamCon CTF 2023</strong><span class="hp-desc">Misc, mobile and more</span></a>
<a class="hp-card" href="Topic31/DoHCTF/"><strong>DoH CTF: Qualifying Round</strong><span class="hp-desc">Least-solved challenges</span></a>
<a class="hp-card" href="Topic31/DoHCTF/Finals/"><strong>DoH CTF: CyberStarters Finals</strong><span class="hp-desc">Finals writeups</span></a>
<a class="hp-card" href="Topic31/UrchinSec/"><strong>UrchinSec CTF</strong><span class="hp-desc">RSA and Fermat&#x27;s factorization</span></a>
<a class="hp-card" href="Topic31/UrchinSec2024/"><strong>UrchinSec CTF 2024</strong><span class="hp-desc">Knapsack and shared-factor RSA</span></a>
<a class="hp-card" href="Topic31/CyberTalents/"><strong>CyberTalents</strong><span class="hp-desc">Reverse engineering with Z3</span></a>
<a class="hp-card" href="Topic39/LFSR/"><strong>LFSR</strong><span class="hp-desc">Berlekamp-Massey solve script</span></a>
<a class="hp-card" href="Topic31/Crypto1/"><strong>XORXOR</strong><span class="hp-desc">Crypto solve script</span></a>
<a class="hp-card" href="Topic31/Authenticator/"><strong>Authenticator</strong><span class="hp-desc">JWT cracking and OTP brute force</span></a>
<a class="hp-card" href="Topic31/Port_Brute/"><strong>Open Port With Authentication</strong><span class="hp-desc">Wordlist brute force</span></a>
</div>
<p class="hp-h3">pwn.college Advent of Pwn, day by day</p>
<div class="hp-pills">
<a class="hp-pill" href="Topic31/AdventOfPWN/">Overview</a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day1/">Day 1 <em>· Naughty-or-Nice list</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day2/">Day 2</a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day3/">Day 3 <em>· process niceness</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day4/">Day 4 <em>· eBPF</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day5/">Day 5 <em>· seccomp</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day6/">Day 6 <em>· blockchain</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day7/">Day 7 <em>· layered payload</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day8/">Day 8</a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day9/">Day 9 <em>· MMIO loader</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day10/">Day 10 <em>· seccomp</em></a>
<a class="hp-pill" href="Topic31/AdventOfPWN/Day12/">Day 12 <em>· angr</em></a>
</div>
</div>

## Code and Lab Scripts

<div class="hp">
<p class="hp-sub">Source files that go with the topics. These open on GitHub.</p>
<div class="hp-grid hp-small">
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/symm"><strong>Symmetric crypto attacks</strong><span class="hp-desc">AES byte flipping, bad modes, S-box, stream ciphers</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/assym"><strong>Asymmetric crypto</strong><span class="hp-desc">RSA with weak primes, signing, modular solving</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/ECC"><strong>Elliptic curves</strong><span class="hp-desc">Point recovery and known-nonce scripts</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/ECBoracle"><strong>ECB oracle</strong><span class="hp-desc">Byte-at-a-time ECB decryption</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/mod_prac"><strong>Modular arithmetic</strong><span class="hp-desc">Euclid, extended Euclid, inverses, roots</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic39/practice"><strong>Encoding and XOR practice</strong><span class="hp-desc">Hex, base64 and XOR warm-ups</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic31/PaddingOracle"><strong>Padding oracle script</strong><span class="hp-desc">Standalone AES-CBC padding-oracle attack</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic41"><strong>Malware development</strong><span class="hp-desc">DLL injection and shellcode loaders in C and C++</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic20"><strong>Process creation and injection</strong><span class="hp-desc">Windows process creation in C</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic28"><strong>IAT parsing</strong><span class="hp-desc">Import Address Table extraction scripts</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic54"><strong>Web server in assembly</strong><span class="hp-desc">bind.s and server.s</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Day2"><strong>Reverse shell in C</strong><span class="hp-desc">shell.c</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Day13"><strong>Man-in-the-middle script</strong><span class="hp-desc">mitm.py</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic50"><strong>Arduino Rubber Ducky</strong><span class="hp-desc">Rubberducky.ino keystroke-injection sketch</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic30/Resources"><strong>Android helpers</strong><span class="hp-desc">File decryption and scraping scripts</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic81"><strong>Mach IPC message</strong><span class="hp-desc">code_to_msg.c</span></a>
<a class="hp-card" href="https://github.com/proflamyt/300days-of-hacking/tree/main/Topic36/Resourses"><strong>Threads and processes</strong><span class="hp-desc">Parallelism examples in Python</span></a>
</div>
</div>

## Topics and Vulnerabilities

<div class="hp">
<p class="hp-sub">Filter by keyword or area. The search bar at the top of the page searches inside every topic.</p>
<input type="text" id="topic-filter" placeholder="Filter topics… (e.g. android, kernel, crypto)" aria-label="Filter topics" />
<div class="hp-chips" id="topic-chips">
<button type="button" class="hp-chip" data-cat="" aria-pressed="true">All</button>
<button type="button" class="hp-chip" data-cat="foundations" aria-pressed="false">Foundations</button>
<button type="button" class="hp-chip" data-cat="web" aria-pressed="false">Web</button>
<button type="button" class="hp-chip" data-cat="network" aria-pressed="false">Network and Wireless</button>
<button type="button" class="hp-chip" data-cat="lowlevel" aria-pressed="false">Linux and Low-Level</button>
<button type="button" class="hp-chip" data-cat="windows" aria-pressed="false">Windows and Red Team</button>
<button type="button" class="hp-chip" data-cat="pwn" aria-pressed="false">Exploitation and Reversing</button>
<button type="button" class="hp-chip" data-cat="crypto" aria-pressed="false">Cryptography and Blockchain</button>
<button type="button" class="hp-chip" data-cat="hardware" aria-pressed="false">Hardware and Embedded</button>
<button type="button" class="hp-chip" data-cat="mobile" aria-pressed="false">Mobile</button>
<button type="button" class="hp-chip" data-cat="cloud" aria-pressed="false">Cloud and DevOps</button>
<button type="button" class="hp-chip" data-cat="ai" aria-pressed="false">AI Security</button>
</div>
<p id="topic-count"></p>
<div class="hp-topics" id="topic-list">
<a class="hp-topic" href="Day1/README.html" data-cat="foundations" data-s="git and github git  github  version-control  contributing foundations beginner"><span class="hp-num">1</span><span class="hp-tt">Git and GitHub</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Day2/README.html" data-cat="foundations" data-s="shells shells  reverse-shell  bind-shell  netcat  c-programming foundations beginner"><span class="hp-num">2</span><span class="hp-tt">Shells</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Day3/README.html" data-cat="foundations" data-s="understanding http http  https  web  protocols  headers  cookies foundations beginner"><span class="hp-num">3</span><span class="hp-tt">Understanding HTTP</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Day4/README.html" data-cat="lowlevel" data-s="linux privilege escalation linux  privilege-escalation  sudo  suid  sgid  kernel  enumeration linux and low-level intermediate"><span class="hp-num">4</span><span class="hp-tt">Linux Privilege Escalation</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day5/README.html" data-cat="network" data-s="pivoting pivoting  port-forwarding  tunneling  ssh  socat  lateral-movement network and wireless intermediate"><span class="hp-num">5</span><span class="hp-tt">Pivoting</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day6/README.html" data-cat="windows" data-s="malware malware  viruses  trojans  ransomware  rootkits  evasion  fileless windows and red team intermediate"><span class="hp-num">6</span><span class="hp-tt">Malware</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day7/README.html" data-cat="foundations" data-s="osint osint  reconnaissance  passive-recon  google-dorking  whois foundations beginner"><span class="hp-num">7</span><span class="hp-tt">OSINT</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Day8/README.html" data-cat="lowlevel" data-s="linux internals linux  processes  namespaces  systemd  files  kernel linux and low-level intermediate"><span class="hp-num">8</span><span class="hp-tt">Linux Internals</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day9/README.html" data-cat="windows" data-s="windows internals windows  kernel  architecture  registry  user-mode  kernel-mode  dll windows and red team advanced"><span class="hp-num">9</span><span class="hp-tt">Windows Internals</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Day10/README.html" data-cat="crypto" data-s="encryption encryption  cryptography  rsa  aes  xor  gpg  openssl  diffie-hellman cryptography and blockchain intermediate"><span class="hp-num">10</span><span class="hp-tt">Encryption</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day11/README.html" data-cat="mobile" data-s="tracking mobile phone from personal laptop android  mobile  location  gps  tracking  java  permissions mobile intermediate"><span class="hp-num">11</span><span class="hp-tt">Tracking Mobile Phone From Personal Laptop</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day12/README.html" data-cat="mobile" data-s="android internals android  dalvik  art  internals  architecture  intent  activity mobile intermediate"><span class="hp-num">12</span><span class="hp-tt">Android Internals</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day13/README.html" data-cat="foundations" data-s="networking networking  tcp-ip  osi-model  protocols  ip  mac  arp foundations beginner"><span class="hp-num">13</span><span class="hp-tt">Networking</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Topic14/README.html" data-cat="windows" data-s="active directory active-directory  windows  kerberos  ntlm  ldap  smb  domain-controller windows and red team intermediate"><span class="hp-num">14</span><span class="hp-tt">Active Directory</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic15/README.html" data-cat="network" data-s="firewall evasion firewall  evasion  nmap  tunneling  dns-tunneling  bypass network and wireless advanced"><span class="hp-num">15</span><span class="hp-tt">Firewall Evasion</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic16/Readme.html" data-cat="crypto" data-s="blockchain blockchain  cryptocurrency  decentralization  consensus  smart-contracts cryptography and blockchain intermediate"><span class="hp-num">16</span><span class="hp-tt">Blockchain</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic17/Readme.html" data-cat="crypto" data-s="smart contracts smart-contracts  solidity  ethereum  blockchain  security  reentrancy cryptography and blockchain intermediate"><span class="hp-num">17</span><span class="hp-tt">Smart Contracts</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic18/Readme.html" data-cat="network" data-s="wireless wireless  wifi  802.11  wpa2  wpa3  deauth  handshake  aircrack network and wireless intermediate"><span class="hp-num">18</span><span class="hp-tt">Wireless</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Day19/" data-cat="network" data-s="arp  network and wireless "><span class="hp-num">19</span><span class="hp-tt">ARP</span><span class="hp-dot " title="unrated"></span></a>
<a class="hp-topic" href="Topic20/ReadMe.html" data-cat="windows" data-s="process injection process-injection  dll-injection  windows  malware  evasion  reflective-dll windows and red team advanced"><span class="hp-num">20</span><span class="hp-tt">Process Injection</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Day21/" data-cat="network" data-s="vpn  network and wireless "><span class="hp-num">21</span><span class="hp-tt">VPN</span><span class="hp-dot " title="unrated"></span></a>
<a class="hp-topic" href="Topic22/README.html" data-cat="web" data-s="cors cors  web-security  same-origin-policy  http-headers  javascript web intermediate"><span class="hp-num">22</span><span class="hp-tt">CORS</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic23/README.html" data-cat="mobile" data-s="android debug shell adb  android  debugging  mobile  apk  logcat mobile intermediate"><span class="hp-num">23</span><span class="hp-tt">Android Debug Shell</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic24/README.html" data-cat="cloud" data-s="containerization docker  containers  namespaces  cgroups  linux  isolation cloud and devops intermediate"><span class="hp-num">24</span><span class="hp-tt">Containerization</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic25/README.html" data-cat="windows" data-s="edr evasion edr  evasion  malware  detection  powershell  antivirus  red-team windows and red team advanced"><span class="hp-num">25</span><span class="hp-tt">EDR Evasion</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic26/README.html" data-cat="lowlevel" data-s="assembly language assembly  x86  x86-64  intel-syntax  registers  stack  low-level linux and low-level advanced"><span class="hp-num">26</span><span class="hp-tt">Assembly Language</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic27/README.html" data-cat="windows" data-s="powershell powershell  windows  scripting  automation  wmi  enumeration windows and red team intermediate"><span class="hp-num">27</span><span class="hp-tt">PowerShell</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic28/README.html" data-cat="windows" data-s="windows and networking windows  networking  smb  ntlm  kerberos  ntfs  permissions  registry  wmi windows and red team intermediate"><span class="hp-num">28</span><span class="hp-tt">Windows and Networking</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic29/README.html" data-cat="pwn" data-s="reverse engineering reverse-engineering  assembly  ghidra  gdb  elf  static-analysis  dynamic-analysis exploitation and reversing advanced"><span class="hp-num">29</span><span class="hp-tt">Reverse Engineering</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic30/README.html" data-cat="mobile" data-s="android hacking android  frida  adb  mobile-security  static-analysis  dynamic-analysis  apk mobile intermediate"><span class="hp-num">30</span><span class="hp-tt">Android Hacking</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic31/README.html" data-cat="foundations" data-s="ctf (capture the flag) ctf  pwn  web  crypto  forensics  reverse-engineering  competition foundations beginner"><span class="hp-num">31</span><span class="hp-tt">CTF (Capture The Flag)</span><span class="hp-dot beginner" title="beginner"></span></a>
<a class="hp-topic" href="Topic32/README.html" data-cat="web" data-s="same-origin policy and cors sop  cors  web-security  same-origin-policy  http-headers  browser-security web intermediate"><span class="hp-num">32</span><span class="hp-tt">Same-Origin Policy and CORS</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic33/README.html" data-cat="foundations" data-s="security research research  methodology  vulnerability-research  bug-bounty  reconnaissance foundations intermediate"><span class="hp-num">33</span><span class="hp-tt">Security Research</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic34/README.html" data-cat="hardware" data-s="side channel attacks side-channel  timing-attack  power-analysis  cache-attack  hardware-security hardware and embedded advanced"><span class="hp-num">34</span><span class="hp-tt">Side Channel Attacks</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic35/README.html" data-cat="hardware" data-s="rtos (real-time operating system) rtos  embedded  real-time  freertos  interrupt  scheduling  microcontroller hardware and embedded advanced"><span class="hp-num">35</span><span class="hp-tt">RTOS (Real-Time Operating System)</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic36/README.html" data-cat="lowlevel" data-s="threads and processes threads  processes  concurrency  linux  scheduling  ipc  race-condition linux and low-level intermediate"><span class="hp-num">36</span><span class="hp-tt">Threads and Processes</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic37/README.html" data-cat="web" data-s="websockets, sse, long polling websockets  long-polling  sse  server-sent-events  http  real-time  web web intermediate"><span class="hp-num">37</span><span class="hp-tt">WebSockets, SSE, Long Polling</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic38/README.html" data-cat="cloud" data-s="devsecops devsecops  devops  security  ci-cd  sast  dast  containers  sca cloud and devops intermediate"><span class="hp-num">38</span><span class="hp-tt">DevSecOps</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic39/README.html" data-cat="crypto" data-s="cryptography cryptography  ecc  xor  modular-arithmetic  elliptic-curve  diffie-hellman  rsa cryptography and blockchain advanced"><span class="hp-num">39</span><span class="hp-tt">Cryptography</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic40/README.html" data-cat="cloud" data-s="aws cloud pentesting aws  cloud  pentesting  iam  s3  lambda  cloudfront  privilege-escalation cloud and devops advanced"><span class="hp-num">40</span><span class="hp-tt">AWS Cloud Pentesting</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic41/README.html" data-cat="windows" data-s="malware development malware  dll-injection  shellcode  process-injection  windows  evasion  pe windows and red team advanced"><span class="hp-num">41</span><span class="hp-tt">Malware Development</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic42/README.html" data-cat="pwn" data-s="exploit development exploit-development  buffer-overflow  gdb  elf  checksec  pwntools  binary-exploitation exploitation and reversing advanced"><span class="hp-num">42</span><span class="hp-tt">Exploit Development</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic43/README.html" data-cat="network" data-s="network security network-security  osi-model  firewall  ids  vpn  dhcp  dns  nat  protocols network and wireless intermediate"><span class="hp-num">43</span><span class="hp-tt">Network Security</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic44/README.html" data-cat="windows" data-s="uac bypass uac  windows  privilege-escalation  bypass  integrity-level  token windows and red team advanced"><span class="hp-num">44</span><span class="hp-tt">UAC Bypass</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic45/README.html" data-cat="windows" data-s="windows privilege escalation windows  privilege-escalation  token-impersonation  unquoted-path  services  registry windows and red team advanced"><span class="hp-num">45</span><span class="hp-tt">Windows Privilege Escalation</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic46/README.html" data-cat="web" data-s="prototype pollution prototype-pollution  javascript  web-security  xss  object-prototype  nodejs web intermediate"><span class="hp-num">46</span><span class="hp-tt">Prototype Pollution</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic47/README.html" data-cat="windows" data-s="windows authentication windows  authentication  ntlm  kerberos  sam  active-directory  tokens  lsass windows and red team intermediate"><span class="hp-num">47</span><span class="hp-tt">Windows Authentication</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic48/README.html" data-cat="web" data-s="oauth 2.0 oauth  oauth2  csrf  state-parameter  authorization-code  web-security web intermediate"><span class="hp-num">48</span><span class="hp-tt">OAuth 2.0</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic49/README.html" data-cat="web" data-s="graphql graphql  api  introspection  mutation  query  web-security  injection web intermediate"><span class="hp-num">49</span><span class="hp-tt">GraphQL</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic50/Readme.html" data-cat="hardware" data-s="arduino rubber ducky / badusb hardware  arduino  hid  rubber-ducky  badusb  physical-security  keystroke-injection hardware and embedded intermediate"><span class="hp-num">50</span><span class="hp-tt">Arduino Rubber Ducky / BadUSB</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic51/README.html" data-cat="network" data-s="shodan dorking shodan  osint  recon  internet-of-things  search-engine  favicon-hash  bug-bounty network and wireless intermediate"><span class="hp-num">51</span><span class="hp-tt">Shodan Dorking</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic52/README.html" data-cat="web" data-s="microservices security microservices  api  docker  kubernetes  service-mesh  jwt  ssrf  container web advanced"><span class="hp-num">52</span><span class="hp-tt">Microservices Security</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic53/README.html" data-cat="web" data-s="http request smuggling http  request-smuggling  transfer-encoding  content-length  web-security  proxy web advanced"><span class="hp-num">53</span><span class="hp-tt">HTTP Request Smuggling</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic54/README.html" data-cat="lowlevel" data-s="web server in assembly assembly  sockets  c  networking  linux  syscalls  low-level linux and low-level advanced"><span class="hp-num">54</span><span class="hp-tt">Web Server in Assembly</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic55/README.html" data-cat="lowlevel" data-s="gdb gdb  debugging  binary-exploitation  assembly  linux  reverse-engineering linux and low-level intermediate"><span class="hp-num">55</span><span class="hp-tt">GDB</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic56/README.html" data-cat="cloud" data-s="kubernetes kubernetes  containers  kubectl  pods  services  cloud  pentesting cloud and devops advanced"><span class="hp-num">56</span><span class="hp-tt">Kubernetes</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic57/README.html" data-cat="web" data-s="cve analysis cve  xss  cookie  eval  javascript  web-security  writeup web intermediate"><span class="hp-num">57</span><span class="hp-tt">CVE Analysis</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic58/README.html" data-cat="web" data-s="xss in react xss  react  javascript  frontend  dangerouslysetinnerhtml  web-security web intermediate"><span class="hp-num">58</span><span class="hp-tt">XSS in React</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic59/README.html" data-cat="windows" data-s="red teaming (windows) red-team  ntlm  kerberos  smb  amsi  bypass  active-directory  evasion windows and red team advanced"><span class="hp-num">59</span><span class="hp-tt">Red Teaming (Windows)</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic62/README.html" data-cat="cloud" data-s="azure cloud pentesting azure  cloud  pentesting  blob-storage  microsoft  enumeration  credentials cloud and devops advanced"><span class="hp-num">62</span><span class="hp-tt">Azure Cloud Pentesting</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic63/README.html" data-cat="cloud" data-s="google cloud pentesting gcp  google-cloud  pentesting  storage  gsutil  iam  cloud-security cloud and devops advanced"><span class="hp-num">63</span><span class="hp-tt">Google Cloud Pentesting</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic64/README.html" data-cat="web" data-s="web attacks web-security  secrets  reconnaissance  bigquery  curl  fuzzing  bug-bounty web intermediate"><span class="hp-num">64</span><span class="hp-tt">Web Attacks</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic65/README.html" data-cat="web" data-s="nginx misconfigurations nginx  misconfiguration  path-traversal  crlf  off-by-slash  web-security web intermediate"><span class="hp-num">65</span><span class="hp-tt">Nginx Misconfigurations</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic67/README.html" data-cat="network" data-s="certificates and pki ssl  tls  certificates  pki  ca  certificate-pinning  handshake  x509 network and wireless intermediate"><span class="hp-num">67</span><span class="hp-tt">Certificates and PKI</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic68/README.html" data-cat="web" data-s="nosql injection nosql  mongodb  injection  database  authentication-bypass  web-security web intermediate"><span class="hp-num">68</span><span class="hp-tt">NoSQL Injection</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic69/README.html" data-cat="web" data-s="frontend vulnerabilities frontend  javascript  postmessage  xss  dom  chrome-devtools  web-security web intermediate"><span class="hp-num">69</span><span class="hp-tt">Frontend Vulnerabilities</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic70/README.html" data-cat="network" data-s="dns spoofing dns  spoofing  dnsmasq  mitm  poisoning  network-security network and wireless intermediate"><span class="hp-num">70</span><span class="hp-tt">DNS Spoofing</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic71/README.html" data-cat="pwn" data-s="rop (return-oriented programming) rop  binary-exploitation  pwntools  return-oriented-programming  libc  got  plt exploitation and reversing advanced"><span class="hp-num">71</span><span class="hp-tt">ROP (Return-Oriented Programming)</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic72/README.html" data-cat="pwn" data-s="heap exploitation heap  ptmalloc  tcache  fastbin  use-after-free  double-free  heap-overflow  pwn exploitation and reversing advanced"><span class="hp-num">72</span><span class="hp-tt">Heap Exploitation</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic73/README.html" data-cat="hardware" data-s="embedded systems embedded  microcontroller  microprocessor  i2c  spi  uart  rtos  firmware hardware and embedded advanced"><span class="hp-num">73</span><span class="hp-tt">Embedded Systems</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic74/README.html" data-cat="lowlevel" data-s="memory paging and virtual memory paging  virtual-memory  x86-64  cr3  page-table  kernel  memory-management linux and low-level advanced"><span class="hp-num">74</span><span class="hp-tt">Memory Paging and Virtual Memory</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic76/README.html" data-cat="windows" data-s="windbg windbg  windows  debugging  reverse-engineering  kernel  malware-analysis windows and red team advanced"><span class="hp-num">76</span><span class="hp-tt">WinDbg</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic77/README.html" data-cat="pwn" data-s="linux kernel exploitation kernel  exploitation  linux  heap  slab  kaslr  smep  smap  lpe exploitation and reversing advanced"><span class="hp-num">77</span><span class="hp-tt">Linux Kernel Exploitation</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic78/README.html" data-cat="windows" data-s="windows injection and hijacking windows  injection  hijacking  edr  iat  eat  dll-injection  syscalls  naked-function windows and red team advanced"><span class="hp-num">78</span><span class="hp-tt">Windows Injection and Hijacking</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic79/README.html" data-cat="lowlevel" data-s="arm64 assembly arm64  aarch64  assembly  apple-silicon  macos  ios  registers  syscalls  pac linux and low-level advanced"><span class="hp-num">79</span><span class="hp-tt">ARM64 Assembly</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic80/README.html" data-cat="pwn" data-s="desktop application security desktop  electron  java  dotnet  thick-client  binary-analysis  decompilation exploitation and reversing intermediate"><span class="hp-num">80</span><span class="hp-tt">Desktop Application Security</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic81/README.html" data-cat="lowlevel" data-s="macos ipc — mach ipc macos  mach-ipc  ports  messages  iokit  pac  xnu  kernel linux and low-level advanced"><span class="hp-num">81</span><span class="hp-tt">macOS IPC — Mach IPC</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic82/README.html" data-cat="lowlevel" data-s="lldb lldb  debugger  macos  ios  arm64  reverse-engineering  xcode linux and low-level intermediate"><span class="hp-num">82</span><span class="hp-tt">LLDB</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic83/README.html" data-cat="foundations" data-s="rust rust  memory-safety  systems-programming  ownership  borrow-checker foundations intermediate"><span class="hp-num">83</span><span class="hp-tt">Rust</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic84/README.html" data-cat="network" data-s="bluetooth security bluetooth  ble  gatt  pairing  piconet  wireless  iot-security network and wireless intermediate"><span class="hp-num">84</span><span class="hp-tt">Bluetooth Security</span><span class="hp-dot intermediate" title="intermediate"></span></a>
<a class="hp-topic" href="Topic85/README.html" data-cat="hardware" data-s="fault injection fault-injection  voltage-glitching  clock-glitching  em-fault-injection  hardware-security hardware and embedded advanced"><span class="hp-num">85</span><span class="hp-tt">Fault Injection</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic86/README.html" data-cat="crypto" data-s="sagemath for cryptography sagemath  mathematics  cryptography  elliptic-curves  modular-arithmetic  algebra cryptography and blockchain advanced"><span class="hp-num">86</span><span class="hp-tt">SageMath for Cryptography</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic87/README.html" data-cat="foundations" data-s="miscellaneous security concepts c  linker  constructor  init-array  pe  elf  low-level foundations advanced"><span class="hp-num">87</span><span class="hp-tt">Miscellaneous Security Concepts</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic88/README.html" data-cat="hardware" data-s="hardware hacking hardware-hacking  jtag  fault-injection  side-channel  uart  boot-rom  embedded hardware and embedded advanced"><span class="hp-num">88</span><span class="hp-tt">Hardware Hacking</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic89/README.html" data-cat="hardware" data-s="vhdl for hardware security vhdl  fpga  hardware  digital-logic  hardware-security hardware and embedded advanced"><span class="hp-num">89</span><span class="hp-tt">VHDL for Hardware Security</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic90/README.html" data-cat="hardware" data-s="firmware and uefi security firmware  uefi  bios  secure-boot  bootkit  embedded-security hardware and embedded advanced"><span class="hp-num">90</span><span class="hp-tt">Firmware and UEFI Security</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic91/README.html" data-cat="pwn" data-s="format string vulnerabilities format-string  printf  exploit-development  binary-exploitation  ctf exploitation and reversing advanced"><span class="hp-num">91</span><span class="hp-tt">Format String Vulnerabilities</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic92/README.html" data-cat="hardware" data-s="uefi internals and debugging uefi  ovmf  edk2  gdb  firmware-debugging  pci  map-file hardware and embedded advanced"><span class="hp-num">92</span><span class="hp-tt">UEFI Internals and Debugging</span><span class="hp-dot advanced" title="advanced"></span></a>
<a class="hp-topic" href="Topic93/README.html" data-cat="ai" data-s="ai red teaming ai-security  llm  prompt-injection  adversarial-ml  red-teaming  jailbreak ai security advanced"><span class="hp-num">93</span><span class="hp-tt">AI Red Teaming</span><span class="hp-dot advanced" title="advanced"></span></a>
</div>
<div class="hp-legend"><span><i class="hp-dot beginner"></i>Beginner</span><span><i class="hp-dot intermediate"></i>Intermediate</span><span><i class="hp-dot advanced"></i>Advanced</span></div>
</div>

<script>
(function () {
  var input = document.getElementById('topic-filter');
  var list = document.getElementById('topic-list');
  var count = document.getElementById('topic-count');
  var chips = document.querySelectorAll('#topic-chips .hp-chip');
  if (!input || !list) return;
  var items = list.querySelectorAll('.hp-topic');
  var total = items.length;
  var cat = '';
  function update() {
    var q = input.value.trim().toLowerCase();
    var shown = 0;
    items.forEach(function (a) {
      var match = (!cat || a.getAttribute('data-cat') === cat) &&
                  (!q || a.getAttribute('data-s').indexOf(q) !== -1);
      a.style.display = match ? '' : 'none';
      if (match) shown++;
    });
    count.textContent = (q || cat) ? 'Showing ' + shown + ' of ' + total + ' topics' : total + ' topics';
  }
  chips.forEach(function (c) {
    c.addEventListener('click', function () {
      cat = c.getAttribute('data-cat');
      chips.forEach(function (o) { o.setAttribute('aria-pressed', o === c ? 'true' : 'false'); });
      update();
    });
  });
  input.addEventListener('input', update);
  update();
})();
</script>
