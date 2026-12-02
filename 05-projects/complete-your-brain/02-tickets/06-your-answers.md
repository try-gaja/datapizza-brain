---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Are why AI stalls, AI in production, and the people and community the three subjects to be known for?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is #1B64F5 the brand blue and #D7342B the logo red, as the stylesheet uses them?

### [[01-foundations/04-narrative/uvp.md]]

- [ ] Is "Personalizzabili come un progetto, veloci come un prodotto" the line you want buyers to repeat?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the 5.5 hours a week measured on a survey of the people trained?
- [ ] Is "+50 GenAI solutions in production" counted across clients, today?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you run a Dual on twenty of a prospect's documents free, before a contract?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Does an average client spend €200k to €300k a year, as reported in October 2026?
- [ ] Is 50 employees the smallest company you sell a programme or a Dual to?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Should a Copilot or Gemini rollout with no production system weigh most in a score?

### [[02-wiki/01-product-marketing/01-context/02-personas/chief-innovation-officer/profile.md]]

- [ ] The chief innovation officer is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/hr-director/profile.md]]

- [ ] The HR director is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-talent-acquisition/profile.md]]

- [ ] The head of talent acquisition is our reading of who buys: is it right, and what would you change?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Pierpaolo D'Odorico still the CEO of Datapizza, as his LinkedIn profile reads on 2026-11-21?
- [ ] Is Giacomo Ciarlini a co-founder, beside Pierpaolo D'Odorico and Alessandro Risaro?

### [[01-foundations/01-identity/category.md]]

- [ ] Do your buyers file Datapizza under AI consulting and implementation?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is a Dual sold as a yearly licence after a one-off integration fee?
- [ ] Is a tech hire through Datapizza Jobs charged as a fee per hire?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Reply, Talent Garden and Codemotion the competitors you meet, with no other to research?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
