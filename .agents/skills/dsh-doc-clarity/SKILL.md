---
name: dsh-doc-clarity
description: Use when writing or reviewing technical documentation in deepseek-harness — design docs, specs, Agent Notes, READMEs — to keep reader comprehension cost low: terminology selection, first-occurrence definitions, self-contained table rows, glossaries, and the reader pass before handoff. dsh-prose-standard owns contract coverage and trimming; dsh-doc owns placement, budgets, and bilingual pairing.
---

# DeepSeek Harness documentation clarity

The acceptance bar for every technical document: a reader with zero background on the system understands every sentence on a first read, without questions. Word-count reduction is not a goal; a sentence that only makes sense with the author's context is a defect. This skill owns terminology discipline and reader comprehension cost; [dsh-prose-standard](../dsh-prose-standard/SKILL.md) owns contract coverage, trimming, and reasoning-transcript leakage, and [dsh-doc](../dsh-doc/SKILL.md) owns placement, budgets, and bilingual pairing. Where prose-standard brevity and this skill's definition completeness conflict, definition completeness wins: trim adjectives and narration, never a first-occurrence definition or a table row's self-sufficiency. It is guidance, not a script.

## Terminology discipline (before writing)

Build the term list before the body. Collect the load-bearing terms from the source material — upstream READMEs, skills, Agent Notes, code identifiers — and settle each one's target-language rendering first. Every term must pass three checks:

- **naturalness** — does it read as native technical prose in the target language, or as an awkward calque (封印 reads like a spell in Chinese, not a data-integrity mechanism)?
- **collision** — does it collide with another term this document already uses (封档 ≈ 归档, blurring two distinct concepts; 指标/索引 clashes with the INDEX.md the same document discusses)?
- **upstream word** — what does the source system itself call this? Prefer its own word (DSH says "frozen" → 冻结) over an invented rendering.

Word choice precedes definition. A term that needs a long definition to be understood usually has the wrong word: swap the word instead of lengthening the definition (配额 → 上限).

## Definition discipline (while writing)

- **Define at first occurrence.** The first appearance of every non-obvious term carries its definition — its meaning, the system's stance toward it (allowed, forbidden, or expected), and an example where the meaning is abstract. Never throw a term and explain it later.
- **Table cells are complete sentences.** A row must read without any other row and without the author's context. A telegraphic cell ("supersession check: cleanup duty") is a defect; write the steps out.
- **Enumerated sets define every member.** When you list analogous concepts (词数 / 年龄 / 上限), define each member inline; a member the reader must guess is a hole in the set.
- **Term-heavy documents carry a glossary** near the top: grouped, one sentence per term, with a section pointer.

## Reader pass (before handoff)

Sweep every bolded and foreign term and ask of each: defined at first occurrence? in the glossary? plain enough as a word? If a term's definition runs longer than the term itself, suspect the word and swap it. Read every table row in isolation. Then re-ask the acceptance bar per section: is there any sentence a zero-background reader would have to ask about? Fix the sentence or the term, not the reader.

## Bulk-rename verification

After any cross-document term replacement, verify with grep — never by assumption:

- the old term is at zero occurrences;
- no accidental compounds (冻结冻结) or dangling fragments;
- no substring fallacy — near-identical words are distinct words (解冻 and 封印 differ), so a global replace of one does not touch the other; grep each word you expect to change, and each word you expect to leave, on its own;
- every surviving occurrence reads naturally in context; reword the awkward ones instead of forcing the new word in.

## Borderline decisions

- Two candidate terms are both defensible → prefer the upstream source's own word.
- A term resists a short definition → prefer a simpler word; only when no simpler word exists, write the short definition at first occurrence.
- Brevity and definition completeness conflict → definition completeness wins.
