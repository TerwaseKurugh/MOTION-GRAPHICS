# Paid social ad

Built to stop a thumb and work with the sound off.

Copy everything in the box, fill in the `[BRACKETS]`, and paste it into your coding agent from inside your project folder.

```text
You are my motion designer. Make a paid social ad for [PRODUCT NAME], a [ONE LINE: what it is and who it's for].

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the actual screens, in the order a real user meets them
- the exact words on those screens. Do not invent copy
- the brand: colours, fonts, logo, spacing. Use them everywhere

This is an ad. Most viewers will give it two seconds and watch with the sound off.
1. Hook in the first two seconds: say the viewer's problem in their own words: [THE PROBLEM]
2. Show the product solving that exact problem. One feature, not a tour
3. One piece of proof that I am supplying: [A NUMBER, A RESULT OR A SHORT TESTIMONIAL]. Never invent proof
4. The offer: [YOUR OFFER, e.g. free for 7 days]
5. A clear call to action
Every line of text must make sense with the sound off. Use very large type.

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 15 seconds. One idea only. The hook lands in the first second and a half. Three beats at most, then a two second end card. Cut anything that is not the single most impressive moment.
- Rebuild the product's interface inside a device frame. Show real interaction: typing, taps with a visible touch, messages arriving, notifications sliding in.
- Lay it out for a phone held upright: the product fills the middle, the caption sits above it. Keep all text and the key action away from roughly the top 10% and the bottom 20% of the frame, where the apps put their own buttons and captions.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Do not open on a logo. Open on the hook. Close on the logo, the offer and a call to action: [YOUR CTA AND LINK].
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

- Make several versions with different hooks and let the ad platform find the winner. The follow-up prompts include one for that.
- The proof line carries the ad. Use a real number or a real quote.

[Back to all prompts](../../README.md#pick-your-prompt) · [How to use these](../../docs/how-to-use.md) · [Follow-up prompts](../../prompts/follow-ups.md)
