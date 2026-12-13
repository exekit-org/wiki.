---
title: Cybersecurity
---

_“Security is not only about understanding technology and code, but also about understanding your own mindset and that of your adversary.”_

The term _cybersecurity_ largely originated in the military domain. _Information security_ is broader: in addition to protecting digital systems, it encompasses the protection of physical media and information storage facilities, such as servers or safes.

In cybersecurity, as in any technical discipline, there is a great deal of jargon, acronyms, and abbreviations. In my opinion, the most important terms are risk, threat, vulnerability, and exploit. You may already be familiar with them, but it is important to understand what they mean from the perspective of a security professional.

### **Risk**

The most fundamental of these four terms is **risk**.

From a security professional's perspective, risk is not simply that “something might go wrong.” It is the likelihood of an undesirable event occurring and the magnitude of the damage it will cause. In simplified terms: **risk = likelihood × impact**. Impact is always measured in relation to an asset, meaning whatever we are protecting: data, services, money, or reputation.

Risk can conveniently be represented along two axes: likelihood and impact. This produces four quadrants:

1. Events with low likelihood and low impact.
2. Events with low likelihood and high impact.
3. Events with high likelihood and low impact.
4. Events with high likelihood and high impact.

The fourth quadrant requires the most attention, while the second is the most deceptive: such events rarely occur, but they can destroy a business.

As cybersecurity professionals, we must always assess risk by asking ourselves: “How likely is a particular attack to occur?” and “What is the worst possible outcome if the attack does occur?”

But where does risk come from in the first place? To answer this question, we need to understand the next term: **threat**.

### **Threat**

A **threat** is a potential cause of an undesirable incident capable of causing harm to an asset we seek to protect. Remember that a threat is not always a person; it can also be a fire, equipment failure, or employee error. Nevertheless, we will primarily focus on human threats, such as:

- Physical intrusion into a target building.
- Development and distribution of malware.
- Phishing and spear phishing.
- Sabotage and attacks against system integrity.
- _And much more..._

A person or group of people behind a threat is referred to as a **threat actor**. There are many different threat actors, varying in their motivations, skills, and resources. I will discuss this in more detail in a separate article.

### **Vulnerability**

For a threat to become a real risk, the target exposed to that threat must be _vulnerable_ in some way. A _vulnerability_ is a weakness that allows a threat to cause harm. Not every flaw is a vulnerability. Consider an analogy: there is a small, noticeable scratch on the mirror in your bedroom. It is a flaw, but not a vulnerability, because the scratch is not sufficient to cause the mirror to break.

### **Exploit**

In cybersecurity literature, the word _exploit_ is used both as a noun and as a verb. As a noun, an exploit is a procedure (or code) used to take advantage of a specific vulnerability. As a verb, to exploit a vulnerability means to carry out a procedure that reliably leverages it to cause harm.

Finally, let us discuss a few more important terms:

- _Attack surface_ describes all points of interaction with our system or network that _may_ be vulnerable to exploitation.
- _Attack vector_ is a specific combination of a vulnerability and a method of exploiting it that may contribute to achieving the threat actor's objectives.
- **Attack** is a deliberate action or sequence of actions aimed at compromising the security of a system.

## **References**

- [NIST — Computer Security Resource Center Glossary](https://csrc.nist.gov/glossary)
- [NIST SP 800-30 Rev. 1 — Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [OWASP — Attack Surface Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [IBM — What Is an Attack Vector?](https://www.ibm.com/think/topics/attack-vector)
