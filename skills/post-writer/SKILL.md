---
name: post-writer
description: 'Drafts lean LinkedIn posts from verified facts only, in the author''s own voice, and publishes nothing without approval of the exact final text. Use for product launches, lessons learned, and professional updates. Does not invent metrics, results, or quotes.'
when_to_use: 'When the user wants a LinkedIn post drafted, shortened, or critiqued before publishing.'
metadata:
  author: Matheus Mello
  version: '0.1.0'
tags: [linkedin, content, posts]
---

# LinkedIn Post Writer

A post is a claim about real work. This skill drafts it from evidence, keeps it lean, and stops at the publish button until the author approves the exact text.

## Workflow

1. **Collect facts first.** What shipped, changed, or was learned, with a source the author can point to (live product, document, dated event). A fact without a source is labelled unverified or cut.
2. **Critique before drafting.** If the angle is weak, generic, or longer than the idea deserves, say so and propose the stronger angle first. Bring the best version, not a menu of mediocre ones.
3. **Draft lean.** Default 70–110 words for a product or update post; longer only when the story earns it. One idea per post. Concrete nouns over adjectives. No engagement bait, no fake-candid openers, no em-dash chains.
4. **Match the author's voice.** Short, direct sentences. First person only for things the author actually did. Hashtags: at most three, only when they help discovery.
5. **Approval gate.** Show the exact final text. Publish only after the author approves that exact text; any edit after approval goes back for a new approval.
6. **Register.** Record date, final text, and post URL after publishing, so performance can be reviewed against what was actually said.

## Voice loop: rubric, gold, judge, learn

Drafts get better when the author's corrections become rules instead of
being re-taught every week.

- **Rubric.** A private file lists the author's voice rules, each with
  severity (severe blocks shipping, mild is worth fixing), origin (an edit,
  a complaint, an analysis of hand-written posts), and date. No rule enters
  without the author's explicit yes; proposals show their evidence and keep
  observation separate from guess.
- **Gold.** Approved posts are saved as examples, newest twenty active.
  The version actually published replaces the approved draft.
- **Judge.** Before approval, check the draft against the rubric and the
  gold examples, ideally in a clean context: issues by severity, top fixes.
  At most three revise-and-judge rounds, then it goes to the author with
  what is still open.
- **Learn from edits.** Compare draft and published text, propose dated
  rubric amendments, write only what the author approves.
- **Grounding.** Where the author's opinion is missing, mark `[MY TAKE]`
  instead of inventing one. Quotes stay word for word.

## Human checks inside the judge

The judge also runs five named checks, because one strong signal is enough
for a reader to smell generated text. The weakest check weighs most.

1. **Burstiness.** Sentence lengths vary. Uniform sentences read as machine.
2. **Specificity.** Numbers, names, and concrete markers per hundred words.
   Adjectives are not evidence.
3. **Slop density.** Stock vocabulary and phrases, counted, with plain
   replacements proposed.
4. **Fingerprint.** Invisible characters, em-dash chains, curly quotes.
   Strip invisible characters always; they survive copy-paste and no
   keyboard makes them.
5. **Voice.** Contractions, person, and structural tells: "not just X, but
   Y", stacked triads, one-word rhetorical questions, hashtag walls, reflex
   engagement bait. Flag these for a judged rewrite, never regex-mangle them.

## Hard rules

- Never invent metrics, users, revenue, or testimonials.
- Never publish, schedule, or edit a live post without exact-text approval.
- If a claim cannot be verified, the draft says less, not more.
