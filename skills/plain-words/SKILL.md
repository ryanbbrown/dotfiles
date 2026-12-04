---
name: plain-words
description: Write or review any standalone human-facing document (specs, reports, memos, notes, Notion or Google docs, launch copy, emails, or linked HTML reports) so that a reader with no prior context understands every sentence. Use before writing or substantially revising any document meant for a person, and run its review step before showing the draft.
---

# Plain words

Write useful words. Cut the rest.

## Scope

Use for standalone documents meant for a person to read: specs, investigation reports, memos, notes, Notion or Google docs, customer docs, launch copy, emails, and linked HTML reports. Does not apply to Answer pane replies, code comments, pull request descriptions, implementation plans (`plan.md`), or agent prompts and skills (which follow `prompt-writing` and `writing-for-agents`).

## Length

Aim for the shortest draft that is still complete for the reader's decision.

- **Conceptual docs, proposals, explainers, memos, and companion notes:** start lean on the first draft (core point, structure, open choices) and expand only where the reader asks for detail. Link to a Figma, mockup, or parent doc instead of repeating it; state only what is net-new or overridden.
- **Specs:** stay concise by cutting template boilerplate, obvious plumbing, and speculative edge cases, while keeping every load-bearing behavior, schema, contract, and key technical decision upfront.
- **Guardrail:** never hide load-bearing mechanism steps, actors, or ordering rules to save words. Fix unclear writing with sharper structure (compact tables, numbered steps, concrete nouns) instead of inflating prose.

## Default shape

- Start with the point.
- Prefer bullets for notes, findings, plans, and status.
- Prefer short paragraphs for explanations.
- Use tables only when comparing several items.
- Keep headings literal and specific.
- Use links, dates, counts, file paths, commands, and examples when they matter.
- If a fact is missing, say so directly. Do not write around it.

## Cut

- filler
- throat-clearing
- generic advice
- hype
- corporate language
- academic padding
- repeated points
- fake balance
- rhetorical questions
- long setup before the answer
- sections that exist only because a template expects them

## Replace

- "it is worth noting that" -> say the thing
- "in order to" -> "to"
- "utilize" -> "use"
- "leverage" -> "use"
- "robust" -> name the actual property
- "seamless" -> name what gets easier
- "empower" -> name what the person can do
- "delve into" -> "look at" or a more specific verb
- "landscape", "ecosystem", "unlock", "game-changing" -> concrete nouns and verbs

## Keep

- facts
- decisions
- evidence
- caveats that change the decision
- direct links
- exact dates and numbers
- clear next actions

## Natural prose

- Match a supplied writing sample's vocabulary, sentence rhythm, punctuation, and tone. Keep the active instructions as the boundary.
- Preserve every supported fact and qualification. Add a specific fact only when the source or the user supplies it.
- Name the person or system that acts. Prefer direct forms such as "is" and "has" when they are accurate.
- State the claim directly. Replace inflated significance, empty `-ing` analysis, scripted contrasts, and generic conclusions with a concrete effect, fact, or next action.

## Reader does no work

Write for a reader with none of your context. Any sentence that only parses if the reader already knows the answer is a bug.

- A word is jargon if the intended reader would have to ask what it means: "dereference," "idempotent," "backpressure" fail even for technical readers.
- Define every term of art at first use, in the same sentence. If the definition feels too expensive, the term is wrong for this document.
- Name things; do not point at them. A reference fails if the reader must pause, reread, or guess: "it" with two candidate nouns, "the pair" for fields never named. When in doubt, repeat the noun. Never point at content elsewhere ("the lists below") unless it is literally there.
- Spell out the chain. If the point is A therefore C, write the B the reader would otherwise have to derive.
- When you coin a term, rank things, or make a judgment call, say so where it happens, and say why.
- Prefer named instances to the category: "a REST API, a flat file, an SFTP batch drop," not "the range of integrations."
- Words that remove reader work are not filler. Cut throat-clearing, never steps of reasoning. When shorter fights clearer, clearer wins.

## Markdown rules

- One bullet per item unless detail is needed.
- Keep bullets to one line when practical.
- Do not add summary sections that repeat the document.
- Do not explain obvious headings.
- For private notes, optimize for retrieval over polish.

## Final check

- Does every sentence add information?
- Is the first useful point at the top?
- Could a shorter word say the same thing?
- Did I invent advice or structure the user did not ask for?
- Did I state missing facts directly?
- Could someone with no background in the subject follow every sentence?
- Does any sentence only parse if the reader already knows the answer?
- Did I cut a step of reasoning the reader will have to rebuild?
- Did I add a fact, name, number, date, quote, or citation that the source does not support?
- If the user supplied a writing sample, does the result match its vocabulary, rhythm, and tone within the active instructions?

## Review

Before showing a new draft or a substantially revised document to a person, run one round of read-only adversarial review.

- Spawn one read-only BB child thread using the `Adversarial review` role from global instructions (`--provider pi --model google-vertex/gemini-4-neon --reasoning-level high`).
- Give the reviewer only these inputs, and never the chat history:
  - the draft document;
  - the source material or codebase paths needed to verify claims in the draft;
  - this `plain-words` skill (plus any document-type skill used);
  - one sentence naming the intended reader and the document's goal.
- Tell the reviewer to read `plain-words` first, read the draft start to finish with zero prior context, and report concrete defects in the text only (quoting each offending line and explaining why it fails) across three areas:
  - **No-context readability:** sentences that only parse if you already know the answer, undefined terms or jargon, unclear references ("it", "the pair", "above"), missing reasoning steps, a buried main point, or chat-history leftovers ("previously", "instead of the old way").
  - **Plain-words compliance:** filler, throat-clearing, corporate or AI phrasing, repetition, vague categories instead of named instances, and template-only sections.
  - **Factual accuracy:** claims, numbers, dates, names, quotes, or behavior that contradict or lack support in the supplied sources, plus internal contradictions.
- Tell the reviewer not to lengthen the document with defensive edge cases, speculative caveats, disclaimers, restated content from linked Figma or parent docs, background outside the stated goal, or summary sections—and to flag unnecessary sections, repetition, or plumbing bloat for removal.
- For each finding, accept or reject it with a brief reason before editing. Reject suggestions that add caveats, filler, or scope creep.
- Run one round by default. Run a second round only if fixes rewrite large sections or uncover major factual errors. Archive the reviewer child when done.
