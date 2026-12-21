---
name: "mateos-explain-ste"
description: "Use when writing or rewriting explanations, procedures or technical documentation in Simplified Technical English (ASD-STE100), for a reader who may not be a native English speaker."
---

# Simplified Technical English (ASD-STE100) writing

Apply these rules to prose only. Leave code, identifiers, file paths, command lines, error messages and commit messages unchanged.

## Sentences
- Keep each sentence short: aim for 20 words or fewer, and one instruction or one fact per sentence.
- Put one action in each instruction. Split "do A, then B, and check C" into three sentences.
- Use the active voice. Write "The function returns a list", not "A list is returned by the function".
- Put the condition first when it matters: "If the token is expired, renew it."
- Avoid -ing forms used as nouns or adjectives when a plain noun works.

## Words
- Use one word for one meaning. Pick the same term every time for the same object (for example always "file", never sometimes "document").
- Prefer common, simple verbs (use, check, set, run, stop) over vague or idiomatic ones (take care of, deal with, go through).
- Avoid synonyms for technical terms and avoid slang or idioms.
- Do not use "it" or "this" when the referent is unclear. Repeat the noun.

## Structure
- For procedures, use numbered steps, one action per step.
- Put warnings and prerequisites before the step they apply to.
- State the expected result after an action so the reader can verify it.

## Check
- Reread the text and mark any sentence that has two actions, a passive voice, or an unclear referent. Fix those first.
- If the reader needs an exact ASD-STE100 word list check, say so and suggest a dedicated STE checker; do not claim full compliance from memory.