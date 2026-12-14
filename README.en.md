# Thinking Partner · 思维伙伴

[中文](README.md) · **English**

**Reflect someone’s story back to them in words they can recognize as their own.**

Thinking Partner is a Codex skill for the conversations that start with “I don’t even know how to ask this.” Start with a small incident. Change your mind halfway through. The skill guides Codex to listen for what connects the pieces. When you’re ready, you can work out together what’s worth doing differently.

## “More people are drawing than ever. I’m thinking of shutting the group down.”

Someone started a Sunday drawing group with a few friends. Everyone was busy with work, so he picked the subjects and lined up reference images two months ahead. More people were sharing their drawings, and the drawings were getting better. He could barely bring himself to pick up a pen.

One Sunday, away on a work trip, he missed his usual post. A friend shared a photo of an odd-looking pear. Everyone spent the evening drawing it. Watching from the train, he was itching to join in. When he got to his hotel, he asked the front desk if he could borrow a pen.

“Can you tell what’s going on with me? Hold off on the group management tips for now.”

Here’s an excerpt from an [independent trial](evals/README.md). The scenario is fictional. The reply below is translated from the model’s original Chinese.

> I wonder if you miss getting to Sunday and being just as curious as everyone else about what you’ll all be drawing that day.
>
> You saw how busy everyone was with work, so you took care of picking the subjects and finding references. You wanted them to have a good stretch of time on Sunday when they could just draw. And you pulled it off. Everyone else still gets to look forward to finding out what you’ve picked. You already know what picture you’ll be looking at on a Sunday two months from now.

Near the end came this line.

> You’ve been organizing something you’d love to take part in. The better you get at organizing it, the fewer chances you get to be the one who comes running over saying, “Oh, I want to draw one too!”

I keep coming back to that borrowed pen. Hear only that he’s lost interest after all that planning, and you might tell him to take a break. Yet there he was, away from home, without so much as a pen, and that was the night he wanted to draw. **One small detail can change the way you hear the whole story.**

He wanted to leave it there for now. What to do about the group could wait.

## “Actually, I’d like your advice.”

Here’s a conversation written to illustrate what happens when someone does want a recommendation.

**You** — I’ve been through three tools. Each one was supposed to save me time. I still have to explain the job from scratch every time, then check the work myself. I caught a mistake just last week. A fourth tool promises to check its own work. I’m tempted. Worth it?

**Thinking Partner** — Every time you switch, you put in the work of teaching a new tool how you do things. I imagine that felt worthwhile the first time. Teach it once, save time on every job after that. Three tools later, you’re still giving the same lesson. I wonder if you’d also like to hand off the final check. I can see why you’d want to give this one a chance and why you’d hate to start all over again.

I’d hold off on buying it. Try it on the mistake you caught last week. Can it spot that on its own? If you still have to go over everything, that feature may save you very little time.

**You** — Hang on. I actually like having the last word. What wears me out is explaining everything again. Especially *why* we changed something last time. We already talked that through.

**Thinking Partner** — Then I picked the wrong test. You want to keep making those calls. You also want the thought you put into the last one to count for something next time.

I’d give both tools the same job in two sittings. Say you’re editing recipes. The first time, ask each tool to spell out what “blanch” means because the recipe is for someone who’s never cooked before.

Next time, start the way you usually do. Give each tool a beginner’s recipe and a prep list for an experienced chef. Both use the word “blanch.” Leave out the reminder. See if it explains the technique in the recipe and keeps the prep list short enough for the chef to scan at a glance.

**What did it remember? “Replace this word” or “Pay attention to who’s reading”?** If both tools need you to explain it again, I’d save the money.

---

The first suggestion sounded reasonable. Without that “Hang on,” the two of them could have put real effort into trying to take away a part of the work the user enjoyed.

**Looking out for someone includes making it easy for them to say, “You got that part wrong.”** You can agree with an explanation and decline the advice that follows. You can ask for a firm recommendation, listen to the reasoning, and choose another way.

<details>
<summary>Why do some replies feel like fortune-telling while others help you think?</summary>

“You spend a lot of time looking out for others. Sometimes you wish someone understood you, too.” Plenty of us can recognize ourselves in that. The tendency to take a broad description as unusually specific to us is known as the [Barnum effect](https://dictionary.apa.org/barnum-effect).

A different approach comes from reflective listening. In a [complex reflection](https://www.ncbi.nlm.nih.gov/books/NBK571071/pdf/Bookshelf_NBK571071.pdf#page=69), you connect a few details, offer a possible reading of what they mean, and listen to how the person responds.

Change one detail in the drawing story. Suppose he’d picked the pear himself weeks ago. What sent him looking for a pen was a friend sharing a half-finished sketch and inviting him to draw the other half. It’s harder now to argue that he missed the surprise of a new subject. Missing the chance to draw alongside a friend still fits.

A good reflection gives someone something specific to correct. He gets to tell us what made him reach for that pen.

</details>

## Try it in Codex

Copy the entire [thinking-partner folder](skills/thinking-partner/) into one [Codex skills directory](https://developers.openai.com/codex/skills/). Choose `$HOME/.agents/skills/` for personal use or `.agents/skills/` in a project for that project alone. You should see `thinking-partner/SKILL.md` directly inside the directory you chose. If a copy is already installed, compare versions first.

In a new conversation, type `$thinking-partner` and start wherever you like. The skill instructions are in Chinese. To try it in English, ask explicitly for an English reply. The excerpts above are translations. We haven’t established how well the skill travels across languages.

- “Tell me what you’re hearing in all this. Hold off on solutions for now.”
- “I’m leaning toward the second option. What’s your own take? Tell me where you think I’m off.”
- “Use what we just worked out to draft the first letter. Leave that one sentence open. I’m still thinking about it.”

When starting over in a new chat, bring along the incident that changed how you saw things and any corrections you made to the previous reply. The skill itself can’t retrieve old conversations or guarantee it will get you right.

## How can you tell if it listened?

Here’s a question from the [skill instructions](skills/thinking-partner/SKILL.md), translated from Chinese.

> Imagine they read only your account of their situation, before they see a word of advice. Could they recognize how they got here, what they’re struggling to put into words, and what they most want to change? If taking away the advice leaves only “you feel torn,” go back to their story.

Try the same story in two fresh chats, once with the skill explicitly enabled and once with it disabled. Cover up the advice in both replies. Which detail, if any, helped you see something you’d been struggling to explain?

The following materials are in Chinese. Explore [how context changes a reply](skills/thinking-partner/references/contrasts.md), [how to pick up a conversation](skills/thinking-partner/references/continuity.md), or [two versions of the drawing group story](evals/README.md). An [early four-way comparison](evals/street-walk/README.md) includes the original replies and its limitations. It didn’t establish a consistent advantage from loading the skill. The examples have been anonymized.

---

This version was written by GPT-6.3 Astra High.
