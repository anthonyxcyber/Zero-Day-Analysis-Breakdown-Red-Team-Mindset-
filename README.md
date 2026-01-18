# Zero-Day-Analysis-Breakdown-Red-Team-Mindset-
In this repository I did not want to make a note taking filler project. I wanted to showcase with my own research everything about Zero Day attacks and why they are incredibly dangerous and what we can do to defend against them. I will go over how they are detected, exploited, created, and destroyed. I intend to demonstrate how attackers behave.

What is a Zero Day exploitation?

A Zero Day attack is known as a vulnerability in a computer's system that is previously unknown to the developers and those capable of mitigating it. An easy way to think of it is like a previously unknown disease infecting a single person before doctors knew about it, just like patient zero that is essentially a zero day on a computer. There is no available patch or "cure" yet for the attack at the time of exploitation, no signature exists yet, bypasses defenses, exploited before defenders are aware, and very high impact with low frequency. 

How they are made?

- starts as a software bug (code)

- This bug is unknown and undetectable at the time

- An attacker discovers said bug

- The root cause is identified (How it can do what it does)

- The attacker weaponizes the bug

- The attacker exploits a system

- Eventually the vulnerability is closed and a patch is released

How are they detected?

-An anomaly will appear for defenders

-Alerts will trigger and analyst will investigate

-Patterns will emerge and will reveal the root cause 

-Once the vulnerability is confirmed a patch will get pushed out 

Essentially they are detected by behavior because as analyst we can't match what we have never seen before.

How are they destroyed?
Once an exploit is contained we can get the root cause fixed and narrowed meaning we find the code and fix the flaws. Systems will be updated and new indicators of compromise will be added to our defensive arsenal for next time. This attack now becomes obsolete and the zero day becomes a not today (bad joke).

Real zero day attacks and damage:

-Code Red Worm (2001): This worm exploited a vulnerability in Microsoft IIS servers and spread rapidly worldwide. It infected over 359,000 systems in less than 14 hours, causing an estimated $2 billion in damages

-SQL Slammer (2003): A fast-spreading worm that caused widespread internet outages by targeting Microsoft SQL Server and MSDE. It affected approximately 250,000 computers globally

-WannaCry (2017): A ransomware attack that spread across 150 countries, infecting around 200,000 computers. The financial losses from the attack could reach up to $4 billion

-Petya/NotPetya (2017): Masquerading as ransomware, this attack caused widespread damage and data loss. It resulted in over $10 billion worth of global damage.

Real Environment Tools for Zero-Day Exploits Detection:

• EDR / XDR (CrowdStrike, SentinelOne, Microsoft Defender)
Detects abnormal process execution, memory abuse, privilege escalation, and lateral movement.

• SIEM Platforms (Splunk, Elastic, Microsoft Sentinel)
Correlates logs across endpoints, servers, and networks to surface unknown attack patterns.

• User & Entity Behavior Analytics (UEBA)
Identifies users or systems behaving outside established baselines.

• Memory Forensics (Volatility)
Exposes fileless malware and in-memory exploitation invisible to disk-based scans.

• Sandboxing & Detonation (Cuckoo Sandbox, Falcon Sandbox)
Safely executes unknown binaries to observe malicious behavior.

• Network Traffic Analysis (Zeek, Suricata)
Detects anomalous network flows, lateral movement, and command-and-control activity.

• Threat Hunting Platforms
Enables hypothesis-driven investigation when no alerts or signatures exist.

• Deception Technologies / Honeypots (Cowrie, T-Pot)
Forces attackers to reveal tactics by interacting with decoy systems.

• MITRE ATT&CK Framework
Maps unknown exploits to known adversary tactics and techniques for faster response.

The Lesson? 
Those attacks taught us that cybersecurity is not about stopping every breach, but about surviving the ones that are guaranteed to happen. Code Red and SQL Slammer proved that automation and speed turn small bugs into global events, while WannaCry and NotPetya showed that unpatched systems, flat networks, and leaked nation-state tools can cause damage on the scale of natural disasters. We now know that prevention alone is a fantasy at internet scale real security comes from rapid patching, network segmentation, behavior based detection, and assuming compromise as a design principle. Awareness today means treating software like a living battlefield systems must be monitored continuously, updates must be ruthless and fast, and resilience matters more than perfection. The core lesson is simple complex systems fail, attackers move faster than humans, and the organizations that survive are the ones built to absorb shock, adapt instantly, and keep operating while under attack. Those attackers thought in terms of scale, reuse, and inevitability hit once, spread everywhere, move faster than response so we beat them by thinking like engineers of failure designing systems that expect compromise, limit blast radius, and turn abnormal behavior into an early warning instead of a catastrophe.
