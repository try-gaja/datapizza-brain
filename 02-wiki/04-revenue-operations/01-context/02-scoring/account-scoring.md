---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-26
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: https://datapizza.tech/it/ai-adoption/ · 05-projects/complete-your-brain/history.md -->

**[HYPOTHESIS] How well an Italian company fits Datapizza, from 0 to 100, read from outside with nobody on a call.** The weights are our reading, built on 2026-11-26 from the two public cases, Allianz and Credem, the Testbusters hire and the clients on the home page, and they are re-derived after the first 30 closed deals, won and lost.

## The rows

[HYPOTHESIS] The weights are our reading. Their customers is deleted, since Datapizza's clients sell to every kind of customer; its points go to Industry, which separates the regulated sectors Datapizza names. Size is written once per segment.

<!-- source: https://datapizza.tech/it/ai-adoption/ · https://datapizza.tech/it/jobs · https://it.linkedin.com/pulse/come-diventare-ai-adoption-expert-una-guida-pratica-giacomo-ciarlini-ecjxf -->
| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | an Italian company, **10** | the Italian entity of a foreign group, **5** | no entity in Italy, **0** |
| 2 | Industry | banking, insurance, pharma or the public sector, **10** | manufacturing, media and publishing, software, consumer goods, **5** | unrelated, **0** |
| 3 | Size | AI stuck in the pilot: 1,000 employees and more; Shadow AI: 500 and more; The rare AI hire: 20 to 1,000, **25** | AI stuck in the pilot: 250 to 1,000; Shadow AI: 100 to 500; The rare AI hire: over 1,000, **13** | AI stuck in the pilot and Shadow AI: under 100; The rare AI hire: under 20, **0** |
| 4 | The role that opens the door | AI stuck in the pilot: a head of AI, innovation or data; Shadow AI: a chief innovation officer or an L&D head; The rare AI hire: a head of talent acquisition; arrived in the last 12 months, **10** | present, **5** | absent, **0** |
| 5 | The technographic tell | Copilot, Gemini or ChatGPT Enterprise rolled out to the workforce, or a GenAI pilot announced, with no production system named, **25** | an AI policy, an AI committee or an AI job title, **13** | none, **0** |
| 6 | Funding or momentum | a strategic plan that names AI, or a round, in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 7 | Hiring into the function | several developer, data or AI roles open, **10** | one, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the headquarters country on the LinkedIn company page and the company register |
| Industry | the LinkedIn industry field and the company's own site |
| Size | the LinkedIn headcount, the annual report for a listed group |
| The role that opens the door | a LinkedIn search on the titles at the company, with their start date |
| The technographic tell | the company's press releases, the Microsoft and Google customer stories, job ads that name Copilot, Gemini or ChatGPT |
| Funding or momentum | the investor relations page, the press, a funding database for a scale-up |
| Hiring into the function | the company's careers page and its LinkedIn jobs |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 5

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
