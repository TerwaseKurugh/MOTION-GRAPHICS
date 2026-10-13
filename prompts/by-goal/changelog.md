# Changelog video

What shipped this week or this month.

Copy everything in the box, fill in the `[BRACKETS]`, and paste it into your coding agent from inside your project folder.

```text
You are my motion designer. Make a changelog video for [PRODUCT NAME], a [ONE LINE: what it is and who it's for].

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the actual screens, in the order a real user meets them
- the exact words on those screens. Do not invent copy
- the brand: colours, fonts, logo, spacing. Use them everywhere

This video covers what shipped in [THIS WEEK / THIS MONTH / VERSION X]. Take the items from [CHANGELOG.md / THE RECENT COMMITS / THIS LIST: ...].
1. Title card: the product name and [THE DATE OR VERSION]
2. The 3 to 5 changes users will care about most. For each one: a tag that says New, Improved or Fixed, a headline, and the change shown working
3. A quick list of the smaller changes
4. Close on where to get the update
Skip internal refactors and anything a user would not notice.

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 30 seconds. Four beats: a hook, two moments of the product working, and the call to action. Nothing stays on screen longer than it takes to read once.
- Rebuild the product's interface inside a device frame. Show real interaction: typing, taps with a visible touch, messages arriving, notifications sliding in.
- Build the layout so one timeline renders both a wide and a vertical version.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the title card. Close on the logo and a call to action: [YOUR CTA AND LINK].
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

- Run this at the end of every release and you have a repeatable update video with almost no extra work.

[Back to all prompts](../../README.md#pick-your-prompt) · [How to use these](../../docs/how-to-use.md) · [Follow-up prompts](../../prompts/follow-ups.md)
