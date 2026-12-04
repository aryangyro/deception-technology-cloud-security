# Deception Technology in Cloud Architecture

Most cloud defence is about keeping attackers out: firewalls, identity checks, patching, encryption. Deception technology does something different. It plants fake assets inside the cloud — fake credentials, fake documents, fake systems — that no legitimate user should ever touch. If someone touches one, they are almost certainly an attacker, and you know within seconds.

This repo is a plain-English write-up of what the research says about deception in the cloud: canary tokens and honeypots, what the measurement studies actually observe, where the approach breaks down, and how to use it in practice.

If you are new to this, start at the top and read down. Every idea is explained before it is used.

## The problem: attackers have days, defenders have minutes

Cloud is where the important systems are now, and the attackers followed them there. The Cloud Security Alliance found that misconfiguration and poor change control cause more cloud incidents than anything else. A well-known example is Capital One in 2019, where a misconfigured firewall let an attacker use SSRF to reach the EC2 metadata service, and about 106 million records were exposed.

But the deeper problem is time. Mandiant's M-Trends report puts the median dwell time — how long an attacker sits in a network before being found — at 11 days in 2024 and 14 days in 2025. For espionage cases it was 122 days. IBM put the average breach lifecycle at 241 days in 2025. Attackers have days or weeks to work.

Most detection is reactive. Signatures only catch what is already known, and anomaly detection flags too much normal activity. Deception flips the question. Instead of looking for bad behaviour, you plant fake assets and wait for someone to touch them.

## The building blocks

Four ideas, all built on the same principle: legitimate users never touch a decoy, so a decoy alert is high-confidence by design.

- **Honeypot** — a fake system built to be probed or attacked. Low-interaction honeypots emulate a few services; medium-interaction ones do more; high-interaction ones are real systems, heavily monitored. The more interaction, the more you learn — and the more it costs to run.
- **Honeynet** — a network of honeypots working together, sharing what they learn about the attacker.
- **Honeytoken** — a fake piece of data: a credential, a document, an API key, a database entry. It looks real, but it exists only to be stolen.
- **Canary token** — a well-known type of honeytoken from Thinkst Canary. A fake AWS key, or a document with a unique URL. If it is used, an alert fires.
- **Honeywords** — fake passwords stored next to the real one, proposed by Juels and Rivest in 2013. If someone logs in with one, the alarm goes off.

## Why cloud changes deception

Deception is an old idea — honeypots go back to the late 1980s — but cloud changes it in a few ways:

1. **The targets are different.** Cloud attacks hit the control plane: stolen API keys, misconfigured storage, the instance metadata service, container registries.
2. **Cloud is elastic.** Decoys can be spun up and torn down in minutes, so large-scale deception is practical in a way it was not on physical hardware.
3. **It is shared and fast-moving.** IP addresses get recycled and services change constantly, which affects what honeypots observe.
4. **There is shared responsibility.** The provider secures the infrastructure, the customer secures what they put in it. Deception is a customer-side control.
5. **The fuse is short.** A cloud credential can be used from anywhere, instantly. Detection in minutes matters far more than detection in days.

## What the research finds

The literature falls into four themes. The detail is in [KEY-FINDINGS.md](KEY-FINDINGS.md); the short version:

**Foundations.** About three decades of research, and the consistent finding is that honeypots, honeytokens, and moving target defence work best together, not alone. No single technique is enough.

**Canary tokens and honeytokens.** The point is precision — any interaction is suspicious. But realism matters: if fake data looks too fake, attackers ignore it. Honeywords are a good idea with slow adoption; a decade after they were proposed, major platforms still do not use them.

**Honeypots in the cloud.** Measurement studies see high, constant volume — about 700 new unique IPs attacking honeypots every day across four clouds — and different activity per provider. Cloud scanners are selective: they avoid empty networks and use Shodan and Censys.

**Frameworks and measurement.** MITRE Engage (2022) is the main framework: start from the goal — decide what you want the attacker to do, then what they need to think, then what they need to see. A decoy without an objective is just logs. Measurement is the weak spot in this field: there is no agreed standard, so studies are hard to compare. The exception is the Tularosa Study, a controlled experiment with over 130 professional red teamers, where decoys plus disclosure had the greatest effect.

## The numbers that matter

| Number | What it means |
| --- | --- |
| 14 days | Global median dwell time in 2025, up from 11 days in 2024 (Mandiant) |
| 122 days | Median dwell time for espionage cases (Mandiant) |
| 7.86 seconds | Fastest time for a planted AWS key to be abused after publication; median 51.19 seconds (Tsouvalas & Nikiforakis, 2026) |
| Under 5 minutes | Time for exposed cloud secrets to be discovered (Orca Security, 2023) |
| ~700 IPs a day | New unique IPs attacking cloud honeypots (Lanka et al., 2023) |
| 0.86 seconds | Mean time to block in a closed-loop Azure honeypot deployment (Chin, 2025) |

The bottom line: deception detects in seconds what traditional detection finds in days — but only for attackers who touch a decoy.

## A conceptual architecture

Three layers, built on the cloud environment itself:

![Cloud deception architecture](architecture-diagram.png)

- **Decoy layer** — canary tokens, honeypots (low and high interaction), decoy data, fake credentials and API keys. Placed where attackers actually go: code repos, CI/CD, shared storage, IAM stores.
- **Collection and analysis layer** — a central telemetry pipeline, SIEM integration, enrichment, anomaly scoring. Deception alerts go into the SIEM at high priority, with clear playbooks.
- **Response layer** — SOC alerts, automated containment, ATT&CK classification, threat-intel feedback.

The flow is simple: an attacker touches a decoy, an alert fires in seconds, the SOC responds. No legitimate user should ever touch a decoy asset, so the alert is high-confidence by design.

## Using it in practice

1. **Start from a goal, using MITRE Engage.** Decide the objective first, then pick the deception. Decoys without an objective are just logs.
2. **Place decoys on the attacker's path.** Code repos, CI/CD, shared storage, IAM stores — not where attackers might wander.
3. **Match realism to the threat.** Low-interaction for scanners, higher interaction for human attackers. If fake data looks too fake, attackers ignore it.
4. **Integrate with the SOC.** Deception alerts into the SIEM, high priority, with clear playbooks. Telemetry feeds existing analysis, not a silo.
5. **Rotate and maintain.** A stale decoy is a detectable decoy. Fake data and honeypots need upkeep.
6. **Start small.** Canary tokens first — cheap and low risk — then honeypots once the SOC is ready.

## The limits

A fair write-up has to include what does not work:

- **Fingerprinting.** Skilled attackers can spot honeypots through unusual timing, incomplete emulation, or known signatures. Once spotted, the decoy is avoided or fed false data.
- **False positives are not zero.** Scanners, security tools, and even legitimate users can trip decoys. One study found a legitimate LLM agent taking the bait.
- **Legal and ethical questions.** Entrapment, liability if a honeypot attacks others, privacy of collected data. Deception needs clear governance.
- **Cost is barely studied.** High-interaction honeypots need maintenance and analysts, and almost no cost-benefit studies exist.
- **Long-term evidence is thin.** Most studies are short, lab-based, or single deployments, and failed deployments rarely get published.

## Glossary

| Term | Meaning |
| --- | --- |
| Deception technology | Planting fake assets (decoys) so that interacting with them reveals an attacker. |
| Honeypot | A fake system built to be probed or attacked. |
| Honeynet | A network of honeypots sharing what they learn. |
| Honeytoken | A fake piece of data, such as a credential or document, planted to be stolen. |
| Canary token | A honeytoken (fake AWS key, document with a unique URL) that fires an alert when used. |
| Honeywords | Fake passwords stored next to the real one; using one sets off an alarm. |
| Dwell time | How long an attacker sits in a network before being found. |
| Control plane | The cloud management layer: APIs, IAM, storage configuration, metadata service. |
| MITRE Engage | A framework for adversary engagement built on ATT&CK, with goals Expose, Affect, Elicit. |
| SIEM | Security information and event management — the central system that collects and analyses security alerts. |
| SOC | Security operations centre — the team that watches alerts and responds. |
| SSRF | Server-side request forgery — tricking a server into making requests it should not make. |

## Further reading

- Zhang & Thing (2021). Three decades of deception techniques in active cyber defense. *Computers & Security*, 106, 102288.
- Javadpour et al. (2024). A comprehensive survey on cyber deception techniques to improve honeypot performance. *Computers & Security*, 140, 103792.
- Tsouvalas & Nikiforakis (2026). Gone in 8 seconds: Uncovering malicious bots operating on public container registries. Proc. ACM CCS '26. DOI: 10.1145/3830454.3846791
- Ferguson-Walter et al. (2021). The Tularosa Study: Can deception be effective? Proc. USENIX Security '21.
- MITRE Engage (2022). A framework and community for cyber deception. engage.mitre.org
- Kelly et al. (2021). A comparative analysis of honeypots on different cloud platforms. *Sensors*, 21(7), 2433.
- Mandiant M-Trends 2025 and M-Trends 2026. Google Cloud.
