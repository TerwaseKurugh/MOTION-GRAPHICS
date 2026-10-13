# Example: a 15 second vertical ad for a habit app

A mobile app, a paid ad, 9:16, 15 seconds.

Built from the [paid social ad](../prompts/by-goal/paid-ad.md) prompt. The product is made up, so you can see what a fully filled-in prompt looks like.

```text
You are my motion designer. Make a paid social ad for Tally, a habit tracker for people who keep quitting habit trackers.

You have access to this repo. Before designing anything, read it so the video shows the real product:
- every screen and the navigation between them, in the order a real user meets them
- the exact words on those screens, including buttons, empty states and notifications. Do not invent copy
- the brand: colours, fonts, app icon, spacing. Use them everywhere

This is an ad. Most viewers will give it two seconds and watch with the sound off.
1. Hook in the first two seconds: say the viewer's problem in their own words: "I start a new habit every Monday and drop it by Thursday"
2. Show the product solving that exact problem. One feature, not a tour
3. One piece of proof that I am supplying: "First app I have used for more than a month." from a user review I am pasting below. Never invent proof
4. The offer: free for 14 days, no card needed
5. A clear call to action
Every line of text must make sense with the sound off. Use very large type.

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 15 seconds. One idea only. The hook lands in the first second and a half. Three beats at most, then a two second end card. Cut anything that is not the single most impressive moment.
- Rebuild the app inside a phone frame. Show real interaction: taps with a visible touch, swipes, sheets sliding up, the keyboard typing, a push notification arriving.
- Lay it out for a phone held upright: the product fills the middle, the caption sits above it. Keep all text and the key action away from roughly the top 10% and the bottom 20% of the frame, where the apps put their own buttons and captions.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Do not open on a logo. Open on the hook. Close on the logo, the offer and a call to action: Start your streak at tally.example.
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1080x1920 at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching my logo to show the level of polish I want. Do not copy it.
```

[Back to all prompts](../README.md#pick-your-prompt) · [How to use these](../docs/how-to-use.md)
