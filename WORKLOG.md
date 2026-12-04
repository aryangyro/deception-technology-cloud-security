# Work Log

## Dec 3–4, 2026 — Deception technology in cloud architecture

### What was done
- Read through 40 sources on deception technology — honeypots, honeytokens, canary tokens, honeywords — and organised them into four themes: foundations, canary tokens and honeytokens, honeypots in the cloud, and frameworks and measurement.
- Wrote up the key findings with the numbers that matter: median dwell time 14 days (Mandiant), fastest planted AWS key abused in 7.86 seconds (Tsouvalas & Nikiforakis, 2026), about 700 new attacking IPs a day on cloud honeypots (Lanka et al., 2023), and 0.86 seconds mean time to block in a closed-loop Azure honeypot deployment (Chin, 2025).
- Drew a conceptual three-layer architecture (decoy layer, collection and analysis layer, response layer) and wrote practical guidance: start from a goal with MITRE Engage, place decoys on the attacker's path, match realism to the threat, integrate with the SOC, rotate and maintain, start small with canary tokens.
- Built this repo around the write-up: a beginner-friendly README, the findings in full, the architecture diagram, and a glossary.

### What went well
- The numbers tell the story on their own. Dwell time measured in days against deception alerts measured in seconds is a contrast that needs no dressing up.
- The four themes fell out of the sources naturally instead of being forced. Foundations, tokens, honeypots, frameworks — each theme has its own clear question and its own clear answer.
- The Tularosa Study gave the measurement theme a solid anchor. Without a controlled experiment, the section would have been mostly "nobody agrees on metrics", which is true but thin.

### Challenges
- Verifying the newest source. The Tsouvalas & Nikiforakis paper (ACM CCS 2026) was reported in secondary coverage first, and the DOI needed checking before it could be cited with confidence. It checked out against the authors' ORCID record: "Gone in 8 Seconds", DOI 10.1145/3830454.3846791.
- Keeping the critical analysis honest. It is easy to write a review that only lists successes, but fingerprinting, false positives, legal questions, and the lack of cost studies are real limits, and leaving them out would have made the write-up weaker.
- The measurement problem. There is no agreed standard for measuring deception, so studies report different things and cannot be compared directly. The write-up says that plainly instead of pretending the numbers line up.
- Keeping the writing human and plain. The subject is technical, but the README is meant to be readable by someone new to the topic, so every term is explained before it is used.

### Status
- Write-up complete: README, key findings, architecture diagram, glossary.
- Repo created Dec 4, 2026.
