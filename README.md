# Write in My Voice

Teach your AI agent to write like you.

## Problem

AI drafts are clean, polite, and all sound the same. Even when an agent removes the obvious AI phrases, what comes back is a neutral voice that isn't yours.

[No AI Slop](https://github.com/petergyang/no-ai-slop) takes AI patterns out of your writing. This skill is the flip side: it teaches your agent how *you* sound. You paste 10–20 emails, messages, or posts you wrote yourself. The agent turns them into a voice profile that records:

- your tone and rhythm
- how you say hello and goodbye
- the phrases you reach for
- the phrases you never use

After that, every draft follows your profile, and every draft gets checked against it before you see it.

## How to install Write in My Voice

The easiest way is to paste this into Claude, Claude Code, Codex, or your favorite coding agent:

```text
Install the /write-in-my-voice skill globally from https://github.com/steevoyang/write-in-my-voice
```

You can also install it with `npx`:

```sh
npx skills add steevoyang/write-in-my-voice --skill write-in-my-voice --global --yes
```

## How to use Write in My Voice

### 1. Set up your voice (once)

```text
/write-in-my-voice set up my voice
```

Then paste 10–20 things you wrote yourself, like emails, texts, and posts. A mix of casual and professional works best. The agent fills in [`voice-profile.md`](skills/write-in-my-voice/voice-profile.md) and shows you a short summary. Correct anything that's off. The more samples you give it, the closer it gets.

### 2. Draft in your voice

```text
/write-in-my-voice draft a reply to Jordan, thanking her for the intro and asking for a 30-minute call next week
```

The agent writes the draft from your profile and runs the self-check before it shows you.

### 3. Check a draft against your voice

```text
/write-in-my-voice does this sound like me? (your draft)
```

The agent points out each line that doesn't match your voice and suggests a fix in your words. It doesn't rewrite unless you ask.

### 4. Tidy up your own text

When you paste something you wrote and ask for a light edit, the agent fixes typos and tightens the wording. It keeps your words, order, and numbers.

## What this skill keeps and checks

1. **Length and rhythm.** How long your messages run, and whether you write one thought per line.
2. **Tone.** Warm or formal, modest or bold, playful or plain.
3. **Openers.** Your greeting for each relationship, and when you skip it.
4. **Closers.** Your sign-off, and the sign-offs you never use.
5. **Your phrases.** Real openers, asks, and sign-offs taken from your samples.
6. **Words to avoid.** Your banned list, plus common AI tells like em dashes, "I hope this finds you well," and "delve."
7. **How you ask.** Direct question or soft ask, and whether you give a time window.
8. **Channel rules.** Email, text, LinkedIn, and X can each sound different.
9. **Language.** Spelling (American or British), and how you write in other languages.
10. **Truthfulness.** It never invents a fact, a feeling, or an experience to make a line sound better.

## Pairs well with

Use [No AI Slop](https://github.com/petergyang/no-ai-slop) to strip AI patterns, then use Write in My Voice to bring your own voice back.

## What's inside

- [`SKILL.md`](skills/write-in-my-voice/SKILL.md) has the workflow: set up, draft, check, and tidy.
- [`voice-profile.md`](skills/write-in-my-voice/voice-profile.md) is the fill-in template for your voice.
- [`eval.md`](skills/write-in-my-voice/eval.md) has the self-check and a few before/after test cases.
- [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) and [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) are the plugin metadata for Claude Code and Codex.

## Your samples stay yours

Your voice profile is built from things you wrote. Keep it private unless you want to share it. If you fork this repo, leave your own `voice-profile.md` out of the commit.

## License

MIT. Author: Stephen Yang
