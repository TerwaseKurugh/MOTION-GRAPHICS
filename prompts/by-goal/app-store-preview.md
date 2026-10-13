# App store preview

The video on your store listing.

Copy everything in the box, fill in the `[BRACKETS]`, and paste it into your coding agent from inside your project folder.

```text
You are my motion designer. Make a app store preview video for [PRODUCT NAME], a [ONE LINE: what it is and who it's for].

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the actual screens, in the order a real user meets them
- the exact words on those screens. Do not invent copy
- the brand: colours, fonts, logo, spacing. Use them everywhere

This is a preview video for [THE APP STORE / GOOGLE PLAY]. The stores have their own rules for length, size and what you may show. Here is the current spec: [PASTE THE STORE'S CURRENT LENGTH LIMIT, RESOLUTIONS AND CONTENT RULES]. Follow it exactly.
1. Open on the app's single best moment, not on a logo
2. [FEATURE 1], shown inside the app
3. [FEATURE 2], shown inside the app
4. [FEATURE 3], shown inside the app
Show the app itself for the whole video. Keep any text overlay short and inside the safe area.

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 30 seconds. Four beats: a hook, two moments of the product working, and the call to action. Nothing stays on screen longer than it takes to read once.
- Rebuild the product's interface inside a device frame. Show real interaction: typing, taps with a visible touch, messages arriving, notifications sliding in.
- Lay it out for a phone held upright: the product fills the middle, the caption sits above it. Keep all text and the key action away from roughly the top 10% and the bottom 20% of the frame, where the apps put their own buttons and captions.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Do not open on a logo. End on the app's name and icon.
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1080x1920 at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching [A REFERENCE VIDEO / MY LOGO] to show the level of polish I want. Do not copy it.
```

## Notes

- Store rules change. Paste the current spec into the brackets instead of trusting any number you find in a prompt, including this one.

[Back to all prompts](../../README.md#pick-your-prompt) · [How to use these](../../docs/how-to-use.md) · [Follow-up prompts](../../prompts/follow-ups.md)
