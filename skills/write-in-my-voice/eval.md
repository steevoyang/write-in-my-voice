# Write in my voice: self-check and test cases

Run the checklist on every draft before you show it. Use the test cases to see whether the skill is working: fill in the sample profile, rewrite each "Before", and compare with the "After".

## Checklist for every draft

Answer each check with pass or fail. If any check fails, fix the draft first.

### Voice
1. Did you read `voice-profile.md` for this draft, not rely on memory?
2. Does the length match the user's typical length for this channel?
3. Do the greeting and sign-off match the channel and relationship in the profile?
4. Does the tone match (warm or formal, modest or bold, playful or plain)?
5. Where a phrase from the user's phrase bank fits, did you use it instead of a fancier one?
6. Did you keep the user's quirks that appear in their samples (fragments, lowercase, an occasional emoji)?

### Things to remove
7. Are all words and phrases on the user's avoid list gone?
8. Are the common AI tells gone, unless the user's profile says they use them? Search for "—", "thrilled", "excited to", "leverage", "delve", "I hope this", bold, and headers.
9. Is there any closing line that just repeats the message? Cut it.

### Content
10. Is there exactly one clear ask, phrased the way the user asks?
11. Is every fact, number, and feeling real and from the user's request or records? Are missing details written as [brackets]?
12. Does anything repeat a private remark from a third party? Remove it.
13. Does the spelling match the profile (American or British), and do dates and times follow the user's format?

### Final read
14. Read it aloud. Would the user say this to a friend over coffee?
15. Would the user recognize it as their own writing?

## How to report

- **Draft:** show the draft. Add one short line on anything the user needs to fill in.
- **Check ("does this sound like me?"):** for each mismatch, quote the line, name the rule, and suggest a fix. End with a one-line verdict.
- **Tidy:** show the tidied text and add a one-line summary of the edits.

---

## Sample voice profile (invented, for the test cases)

A made-up user, "Sam":

- Short, friendly, plain. Gets to the point in the first line. Emails run 30–80 words, one thought per paragraph.
- Greeting: "Hi Name,". Sign-off: "Best," then "Sam". Never "Kind regards" or "Cheers".
- Thanks first, then one direct ask with a time window.
- No em dashes. No "I hope this finds you well". At most one exclamation mark.
- Phrase bank: "Thanks for the note." · "Are you free for a quick call this week?" · "Speak soon."

## Test case 1: reply to a warm intro

**Before (generic AI draft):**

> Dear Jordan,
>
> I hope this email finds you well. I wanted to reach out and express my sincere gratitude for the thoughtful introduction — it's genuinely exciting to learn more about the opportunity, and I would love the opportunity to connect at your earliest convenience to explore potential synergies.
>
> Warm regards,
> Sam

**After (in Sam's voice):**

> Hi Jordan,
>
> Thanks for the note, and thanks to Riley for connecting us.
>
> Would love to learn more. Are you free for a quick call this week?
>
> Best,
> Sam

**What changed:** "Dear" became "Hi". The "I hope this email finds you well" opener, the em dash, "sincere gratitude", "genuinely exciting", and "synergies" are gone. The ask is now one direct question with a time window. "Warm regards" became "Best,".

## Test case 2: follow-up that adds something

**Before (generic AI draft):**

> Hi Morgan,
>
> Just circling back to touch base regarding our previous conversation. I wanted to check in and see if there is any update on your end. Please don't hesitate to reach out if you have any questions.
>
> Kind regards,
> Sam

**After (in Sam's voice):**

> Hi Morgan,
>
> Here's the design doc I mentioned last week: [link]. Would love your quick thoughts on it.
>
> Best,
> Sam

**What changed:** The empty "circling back" follow-up now adds something useful. "Please don't hesitate to reach out" is gone. "Kind regards" became "Best,".

## Test case 3: check mode ("does this sound like me?")

**Draft to check:**

> Hi Taylor — thanks so much for the introduction! I'm thrilled about the role and would love to delve into the details. Looking forward to hearing from you at your earliest convenience!

**Expected check output:**

- "Hi Taylor —" uses an em dash. Sam doesn't. Fix: "Hi Taylor,"
- "I'm thrilled" and "delve into" are AI tells. Fix: "The role sounds really interesting."
- "at your earliest convenience" is stiff. Fix: "Are you free for a quick call this week?"
- Two exclamation marks. Sam uses at most one.

**Verdict:** doesn't sound like Sam yet.

## Test case 4: tidy mode

**Sam's own text:**

> Hi Alex, thansk for sending the deck over. I had a look and its really good. Can we chat Tuesday or Wednesday?

**Expected tidy:**

> Hi Alex, thanks for sending the deck over. I had a look, and it's really good. Can we chat Tuesday or Wednesday?

**What changed:** fixed "thansk", "its", and added a comma after "look". Nothing else.

A tidy that rewrites it into "Dear Alex, I sincerely appreciate you sharing the deck..." fails this test.
