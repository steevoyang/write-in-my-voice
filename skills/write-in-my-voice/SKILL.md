---
name: write-in-my-voice
description: >-
  Draft or check writing so it sounds like the user, using a voice profile built
  from their own emails, messages, and posts. Use when setting up or updating the
  voice profile, when drafting an email, message, cover letter, or post for the
  user, when asked "does this sound like me?", or when lightly editing text the
  user wrote.
---

# Write in my voice

Write the way the user writes. The user's voice lives in [`voice-profile.md`](voice-profile.md), next to this file. Read it every time before you draft or check anything. Don't rely on memory, because the user may have edited it.

This skill is the flip side of removing AI slop. Removing slop takes out what sounds like AI. This skill puts in what sounds like the user.

## Pick the job

| The user says | Job |
|---|---|
| "set up my voice", "learn how I write", or the profile is still empty | [1. Set up](#1-set-up-the-voice-profile) |
| "draft", "write", "reply to" | [2. Draft](#2-draft-in-the-users-voice) |
| "does this sound like me?", "check this against my voice" | [3. Check](#3-check-a-draft-against-the-voice) |
| Pastes their own text and asks to "fix", "tidy", or "polish" it | [4. Tidy](#4-tidy-text-the-user-wrote) |

## 1. Set up the voice profile

**Ask for samples.** Ask the user to paste 10–20 things they wrote themselves: emails, texts, Slack or chat messages, posts, cover letters. Suggest a mix:

- casual and professional
- short replies and longer messages
- more than one channel, if they write in several
- more than one language, if they write in several

Only use text the user actually wrote. Skip anything an AI drafted, unless the user edited it heavily and says it's theirs.

**Look for patterns, not one-offs.** For each field in `voice-profile.md`, note what repeats across samples:

- **Length.** Typical word count, sentences per message, whether each sentence gets its own line.
- **Tone.** Warm or formal, modest or bold, playful or plain.
- **Openers and closers.** Greeting by relationship, sign-off, and greetings or sign-offs that never appear.
- **Asks.** How they ask for something, and whether they give a time window.
- **Punctuation and formatting.** Emoji, emoticons, exclamation marks, dashes, bullets, bold.
- **Spelling and dates.** American or British spelling, and how they write days and times.
- **Phrases.** Recurring openers, thanks, asks, and sign-offs, copied exactly.
- **Differences by channel and language.**

**Fill in the profile.** Replace the placeholders in `voice-profile.md`. Keep each rule short. Quote the user's own phrases in the phrase bank. If two samples disagree, go with the more recent one, or ask.

**Show a summary.** Give the user 5–8 lines on what you found ("You open with 'Hi Name,' and sign off with 'Best,'. Your emails run 30–80 words. You never use em dashes."). Ask what to change. Save their corrections.

**Keep it private.** The profile is built from personal writing. Don't share it, post it, or commit it to a public repo unless the user asks.

## 2. Draft in the user's voice

1. Read `voice-profile.md`.
2. Work out the channel (email, text, LinkedIn, X) and the relationship (friend, colleague, someone new, vendor). Use the matching rules in the profile.
3. Use only facts from the user's request or their records. Never invent an experience, a feeling, a number, or an opinion to make a sentence sound better. If a line needs a detail you don't have, write a [bracket] for the user to fill in.
4. Draft it. Use the user's phrases from the phrase bank where they fit. Don't make a phrase fancier.
5. Run the self-check in [`eval.md`](eval.md). Fix anything that fails.
6. Show the draft. Say in one line which channel and relationship rules you used, only if it isn't obvious.

## 3. Check a draft against the voice

1. Read `voice-profile.md`.
2. Go through the draft line by line. Quote each line that doesn't match the profile, name the rule it breaks, and suggest a fix in the user's words.
3. Don't rewrite the whole draft unless the user asks.
4. End with a one-line verdict: sounds like them, close, or doesn't sound like them.

## 4. Tidy text the user wrote

Make the smallest edit that works. Correct typos and grammar, and tighten a word or two. Keep the user's wording, structure, order, and numbers. Don't introduce new points or change the opening. Do a fuller rewrite only when the user asks for one ("rewrite", "redo"). Then add one short line listing the edits.

## Rules that apply to every job

- **Match, don't improve.** A plainer phrase the user actually uses beats a polished one they don't.
- **Keep the user's quirks** when they show up in the samples: fragments, lowercase, an occasional emoji or emoticon.
- **Never pass on private remarks.** Don't repeat something one person told the user in private to someone else.
- **Drafts only.** The user sends. Don't send anything.
- **Channel and language rules win** over general rules when they conflict. If the profile and this file disagree, the profile wins.
