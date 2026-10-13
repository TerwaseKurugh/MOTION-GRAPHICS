# Launch video

The one you post on launch day.

Copy everything in the box, fill in the `[BRACKETS]`, and paste it into your coding agent from inside your project folder.

```text
You are my motion designer. Make a launch video for [PRODUCT NAME], a [ONE LINE: what it is and who it's for].

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the actual screens, in the order a real user meets them
- the exact words on those screens. Do not invent copy
- the brand: colours, fonts, logo, spacing. Use them everywhere

This is the video people see on launch day, so it has to explain the product to someone who has never heard of it.
1. Open on the problem in one line: [THE PROBLEM, IN YOUR USER'S WORDS]
2. Reveal the product and what it is in one line
3. [CORE FEATURE 1], shown working
4. [CORE FEATURE 2], shown working
5. [CORE FEATURE 3], shown working
6. The payoff: [WHAT THE USER NOW HAS THAT THEY DID NOT HAVE BEFORE]

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 60 seconds. That is about eight seconds per feature, with a short open and close. Before writing any animation, decide how many seconds each part gets and show me the plan.
- Rebuild the product's interface inside a device frame. Show real interaction: typing, taps with a visible touch, messages arriving, notifications sliding in.
- Build the layout so one timeline renders both a wide and a vertical version.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the problem line, not on the logo. Close on the logo, what the product does in three words, and a call to action: [YOUR CTA AND LINK].
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1920x1080 for desktop and 1080x1920 for Instagram and X, at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching [A REFERENCE VIDEO / MY LOGO] to show the level of polish I want. Do not copy it.
```

## Notes

- Fill in every bracket. The more specific the steps, the better the result.

[Back to all prompts](../../README.md#pick-your-prompt) · [How to use these](../../docs/how-to-use.md) · [Follow-up prompts](../../prompts/follow-ups.md)
