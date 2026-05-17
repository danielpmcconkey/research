# Immigration Research — May 2026

## Original prompt

> I need help with a research task for my brother. He and I were talking politics today and he expressed frustration with being able to understand the actual facts behind political "hot button" topics. So I offered to use you to help. We settled on the topic of immigration in the US. I'm looking for you to help me design a research task for claude agents to arrive at primary source facts behind some of his open questions. I would not want you to use your training data. I would want you to conduct web research across multiple agents, find articles that cite their sources, verify those sources, have you quote the facts, maybe provide summaries, and to definitiely provide concrete , non-hallucinated links to those facts for him to verify. The questions he has:
>
> 1. Since Jan 20, 2025 (when Trump took office) have American Citizens been deported by ICE or the US Border Patrol or any government agency in the name of immigration. And, if so, ROM on how many. Is it 2, 100, 1000, etc.?
> 2. Has the US been sending either US Citizens or people who are otherwise legally in the US to detainment centers (eg Alligator Alcatraz)? If so, ROM how many.
> 3. Has the US been detaining people who arrived legally and who are trying to follow the legal processes toward attaining full legal residency?
> 4. Is it currently possible and practical for a Mexican or Guatamalan citizen to obtain legal US residence and a green card?

## Refining the brief

Before launching the research, Claude asked four clarifying questions to lock down the methodology.

**Q: How should the final research be delivered?**
A: Both — a markdown file and an in-conversation summary.

**Q: How thorough should each agent be?**
A: Thorough. 10–20+ searches per agent, every link verified by fetching it.

**Q: How should agents handle politically contested claims?**
A: *"Present opinions from multiple perspectives, but facts from primary sources that demonstrate those opinions are wrong or misleading need to be presented much more strongly. This isn't about understanding how Republicans or Democrats feel. It's about finding the underlying facts."*

**Q: Where should source priority sit? (federal agency data / court records / Congressional & GAO / investigative journalism)**
A: *"can we not strive for all of these? Each can be trusted for different things"*

## Process

Four independent Claude research agents were each given one question and a strict rule: **no claims from training data — every fact must come from a web source actually fetched and verified during the research.** Each agent ran 15+ web searches across federal agency sites (ICE, DHS, USCIS, DOJ/EOIR, State Dept, GAO), court records (CourtListener, Justia), Senate/Congressional records, TRAC at Syracuse, and major news outlets. Every cited URL was verified by fetching it. Where primary sources contradict popular political narratives — from either side — the facts are stated plainly.

After all four agents reported back, their findings were consolidated into a single summary document.

## Reports

Start here:
- **[SUMMARY.md](./SUMMARY.md)** — consolidated findings across all four questions, written to stand on its own

Detailed per-question reports with every quote, link, and verification status:
- **[q1-citizens-deported.md](./q1-citizens-deported.md)** — Have US citizens been deported?
- **[q2-legal-residents-detained.md](./q2-legal-residents-detained.md)** — Are citizens and legal residents being detained? What is "Alligator Alcatraz"?
- **[q3-legal-process-detentions.md](./q3-legal-process-detentions.md)** — Are people following legal processes being detained?
- **[q4-green-card-practicality.md](./q4-green-card-practicality.md)** — Is a legal green card pathway available to typical Mexican or Guatemalan citizens?
