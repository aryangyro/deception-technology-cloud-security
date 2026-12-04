# Key Findings: Deception Technology in Cloud Architecture

A summary of what the literature says, organised into the four themes the research falls into, plus the critical analysis. The full list of sources is 40 papers; this file covers the studies that carry the most weight.

## Theme 1: Foundations

About three decades of research, from the late 1980s to today.

- **Zhang & Thing (2021)** reviewed honeypots, honeytokens, and moving target defence from the late 1980s to 2021, and found the three work best together, not alone.
- **Javadpour et al. (2024)** surveyed deception techniques for honeypots and honeynets — mimicking, fake cooperation, deceptive databases, honeytoken bait — and concluded no single technique is enough.
- **Han et al. (2018)** built a taxonomy so different techniques can be compared on the same terms.
- **Fan et al. (2018)** split honeypots into two parts: the decoy, which is the fake thing, and the captor, the program that records what happens.
- **Sayari & Rekhis (2025)** surveyed deception across domains — cloud, IoT, industrial systems — and mapped techniques to MITRE ATT&CK, D3FEND, and Engage.

Takeaway: the field agrees on combining techniques. A honeypot alone, or a honeytoken alone, is weaker than the two together.

## Theme 2: Canary tokens and honeytokens

The point of this theme is precision. Any interaction with a canary token is suspicious, because no legitimate user should ever touch it.

- **Realism matters.** Petridou & Spathoulas (2025) found that if fake data looks too fake, attackers ignore it. The detail level changes the outcome.
- **Honeywords are a good idea with slow adoption.** Juels & Rivest proposed them in 2013, but Das (2025) found they are still not adopted by major platforms after a decade.
- **The speed is what stands out.** Tsouvalas & Nikiforakis (2026) planted AWS keys in public container images and found the fastest was used 7.86 seconds after publication, with a median of 51.19 seconds. Industry agrees: Orca Security (2023) found exposed secrets discovered in under 5 minutes, and a GitHub AWS key used within 2 minutes.

Takeaway: canary tokens detect credential theft in seconds, and they are cheap. The open question is realism — a decoy that looks fake gets ignored.

## Theme 3: Honeypots in the cloud

What the measurement studies actually see when honeypots are deployed on real clouds.

- **Kelly et al. (2021)** found honeypots on AWS, GCP, and Azure saw different activity per provider over three weeks. Different clouds, different attackers.
- **Lanka et al. (2023)** found about 700 new unique IPs attacked their honeypots every day across four clouds. The volume is high and constant.
- **Izhikevich et al. (2023)** found cloud scanners are selective: they avoid empty networks and use Shodan and Censys, and at least 15% of traffic is misclassified if cloud behaviour is ignored.
- **Spahn et al. (2023)** found attackers reached a container orchestration honeypot within minutes, and collected 94 days of attack data.
- **Elzer et al. (2026)** traced the cloud metadata attack chain: SSRF probes to 169.254.169.254, credential theft, then XMRig cryptomining. That is exactly the chain deception should catch.

Takeaway: cloud honeypots see real, constant attack traffic, and the attacks follow a recognisable chain from probing to credential theft to exploitation.

## Theme 4: Frameworks and measurement

- **MITRE Engage (2022)** is the main framework for adversary engagement, built on ATT&CK, with three goals: Expose, Affect, Elicit. The key point is to start from the goal: decide what you want the attacker to do, then what they need to think, then what they need to see.
- **Measurement is the weak spot.** There is no agreed standard. Studies report detection time, dwell time, or attack counts, so they are hard to compare.
- **The exception is the Tularosa Study** (Ferguson-Walter et al., 2021): a controlled experiment with over 130 professional red teamers, where decoys plus disclosure had the greatest effect.
- **The dwell-time gap.** Mandiant says median dwell time is 14 days, but deception alerts fire in seconds. The catch is that not every attacker touches a decoy.
- **Machine learning is arriving.** Sridhar et al. (2026) found Random Forest best on honeypot data with an F1 of 84.3%, and Bridges et al. (2025) found LLM honeypots promising but mostly prototypes.

Takeaway: plan from the goal, not from the tool. And the field needs standard metrics before studies can be compared properly.

## Critical analysis: limits and risks

- **Fingerprinting.** Skilled attackers can spot honeypots through unusual timing, incomplete emulation, or known signatures. Once spotted, the decoy is avoided or fed false data.
- **False positives are not zero.** Scanners, security tools, and even legitimate users can trip decoys. One study found a legitimate LLM agent taking the bait.
- **Legal and ethical questions.** Entrapment, liability if a honeypot attacks others, privacy of collected data. Deception needs clear governance.
- **Cost is barely studied.** High-interaction honeypots need maintenance and analysts, and almost no cost-benefit studies exist.
- **Long-term evidence is thin.** Most studies are short, lab-based, or single deployments, and failed deployments rarely get published.

## Recommendations

1. **Deploy canary tokens as a baseline.** Cheap, low risk, they detect credential theft in seconds. Put them in repos, CI/CD, storage, and IAM stores.
2. **Add honeypots once the SOC is ready.** Start low-interaction, move higher where the threat justifies it, and feed the telemetry into existing analysis, not a silo.
3. **Plan with MITRE Engage.** Goal first, then activities mapped to ATT&CK. Avoid deploying decoys without an objective.
4. **Measure it.** Track time to first interaction, time to alert, time to response, and false positive rate.
5. **Close the research gaps.** Longer studies, standard metrics, cost-benefit analysis, and work on AI-driven attackers.

## Sources cited here

- Zhang & Thing (2021), *Computers & Security*, 106, 102288.
- Javadpour et al. (2024), *Computers & Security*, 140, 103792.
- Han et al. (2018). Deception techniques taxonomy.
- Fan et al. (2018). Anatomic view of honeypot systems.
- Sayari & Rekhis (2025). Cyber deception across domains.
- Petridou & Spathoulas (2025). Honeytokens testbed.
- Juels & Rivest (2013). Honeywords.
- Das (2025). Advancing honeywords.
- Tsouvalas & Nikiforakis (2026). Gone in 8 seconds. Proc. ACM CCS '26. DOI: 10.1145/3830454.3846791
- Orca Security (2023). Exposed secrets discovery time.
- Kelly et al. (2021), *Sensors*, 21(7), 2433.
- Lanka et al. (2023). Magnets to adversaries: cloud servers.
- Izhikevich et al. (2023). Cloud watching. Proc. ACM IMC '23.
- Spahn et al. (2023). Container orchestration honeypot.
- Elzer et al. (2026). Cloud metadata attack chain.
- MITRE Engage (2022). engage.mitre.org
- Ferguson-Walter et al. (2021). The Tularosa Study. Proc. USENIX Security '21.
- Sridhar et al. (2026). Machine learning on honeypot data.
- Bridges et al. (2025). LLM honeypots.
- Mandiant M-Trends 2025 and M-Trends 2026.
- IBM Cost of a Data Breach Report 2025.
- Chin (2025). Honeypot threat intel framework, closed-loop Azure deployment.
