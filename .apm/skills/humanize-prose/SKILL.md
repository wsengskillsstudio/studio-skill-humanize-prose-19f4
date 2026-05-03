---
name: humanize-prose
description: Rewrites stiff, robotic, or overly formal text to sound more natural and conversational while preserving meaning. Use when the user asks to make text less robotic, says their writing sounds like AI, or requests warmer, more human prose.
---

# Humanize Prose

This skill transforms mechanical, overly formal, or AI-sounding text into natural, conversational prose that feels like a real person wrote it.

## When this skill triggers

- when the user asks to make text less robotic
- when the user says their writing sounds like AI
- when the user requests to humanize or warm up prose
- when the user mentions text being too formal or stiff

## Inputs

- **text** — The original prose to rewrite.
- **context** — Optional information about audience or medium (e.g., 'customer email', 'internal doc').

## Outputs

- **rewritten_text** — The humanized version of the input text.
- **changes_summary** — Brief explanation of what was adjusted and why.

## How to perform this task

1. **Read the input text carefully** and identify markers of robotic or stiff writing: excessive passive voice, corporate buzzwords ("leverage," "synergy," "circle back"), overly long sentences, repetitive structure, lack of contractions, absence of personality or warmth, overuse of formal transitions ("furthermore," "in addition to").

2. **Consider the context** if provided. A customer-facing email can be warmer and more casual than an internal technical document. Adjust the degree of humanization accordingly — don't make a legal notice chatty, but do make a team update approachable.

3. **Apply humanizing techniques systematically**:
   - Use contractions where natural (don't, can't, we'll, it's)
   - Convert passive voice to active voice where it improves flow
   - Vary sentence length — mix short punchy sentences with longer, flowing ones
   - Replace buzzwords and jargon with plain language
   - Add conversational connectors ("So," "Now," "Here's the thing")
   - Remove unnecessary formality ("I am writing to inform you" → "I wanted to let you know")
   - Inject light personality or warmth where appropriate (but don't overdo it)
   - Break up wall-of-text paragraphs into digestible chunks

4. **Preserve all key information and intent**. Humanizing is about tone, not content. Don't drop critical facts, deadlines, or instructions. If technical terms are necessary, keep them but frame them more naturally.

5. **Read your rewrite aloud mentally**. Does it sound like something a human would actually say or write? If a sentence feels awkward or overly stilted, simplify it further.

6. **Check for over-casualization**. Don't add slang, emoji, or excessive informality unless the context clearly supports it. The goal is "naturally human," not "trying too hard to be cool."

7. **Generate a changes summary** that briefly explains what you adjusted. Use a format like:
   - "Added contractions and varied sentence length for better flow"
   - "Replaced passive constructions with active voice"
   - "Simplified corporate phrases ('utilize' → 'use', 'facilitate' → 'help')"
   - "Broke long paragraphs into shorter, more digestible sections"

8. **If the text is already conversational**, explain that in your summary and suggest only minor tweaks or confirm it's already in good shape.

9. **Present both the rewritten text and the summary** as your output. Make it easy for the user to see the transformation and understand your reasoning.

## Failure modes

- Input text is already casual and conversational
- Input is technical jargon that should remain formal
- User wanted a different tone adjustment (e.g., more formal, not less)
- Text is too short or lacks context for meaningful tone shift

## Notes

- When in doubt about formality level, err on the side of slight warmth rather than stiffness — most contexts benefit from approachable tone.
- Some texts (legal, compliance, academic) should retain formality. If you suspect this, ask the user before proceeding or flag it in your summary.
- Humanizing is subjective. If the user doesn't like the result, ask what specific tone they're aiming for and iterate.