# Tutorial

Teaches one task, step by step.

Copy everything in the box, fill in the `[BRACKETS]`, and paste it into your coding agent from inside your project folder.

```text
You are my motion designer. Make a tutorial video for [PRODUCT NAME], a [ONE LINE: what it is and who it's for].

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the actual screens, in the order a real user meets them
- the exact words on those screens. Do not invent copy
- the brand: colours, fonts, logo, spacing. Use them everywhere

This is a tutorial. The viewer wants to do this themselves right after watching: [THE TASK, e.g. set up your first project].
1. Show the finished result first, for a few seconds, so they know where this is going
2. [STEP 1]
3. [STEP 2]
4. [STEP 3]
5. [STEP 4]
6. The finished result again, then a recap card listing the steps
Keep a step counter on screen. Pause briefly on the result of each step so it can be read. Slower and clearer beats faster here.

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is about 90 seconds. Break it into numbered chapters, one per feature. Vary the pace so it never drags: quick through the simple steps, a little longer on the impressive ones. Before writing any animation, decide how many seconds each chapter gets and show me the plan.
- Rebuild the product's interface inside a device frame. Show real interaction: typing, taps with a visible touch, messages arriving, notifications sliding in.
- Lay it out for a wide screen: the product on one side, the caption beside it, and use the width for camera moves.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the finished result with the title of the tutorial over it. Close on the recap card and a call to action: [YOUR CTA AND LINK].
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1920x1080 at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching [A REFERENCE VIDEO / MY LOGO] to show the level of polish I want. Do not copy it.
```

## Notes

- Fill in every bracket. The more specific the steps, the better the result.

[Back to all prompts](../../README.md#pick-your-prompt) · [How to use these](../../docs/how-to-use.md) · [Follow-up prompts](../../prompts/follow-ups.md)
