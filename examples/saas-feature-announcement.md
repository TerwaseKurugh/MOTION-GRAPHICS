# Example: a 30 second feature announcement for a web app

A web app, a feature announcement, wide and vertical, 30 seconds.

Built from the [feature announcement](../prompts/by-goal/feature-announcement.md) prompt. The product is made up, so you can see what a fully filled-in prompt looks like.

```text
You are my motion designer. Make a feature announcement video for Ledgerly, a simple invoicing app for freelancers.

You have access to this repo. Before designing anything, read it so the video shows the real product:
- the routes and pages, in the order a real user meets them
- the components and the exact words on them. Do not invent copy
- the design tokens: colours, fonts, logo, spacing, corner radius. Use them everywhere

This video announces one new feature: Auto-chase. Do not tour the rest of the product.
1. The old way, for a few seconds only: writing awkward "just checking in" emails for every late invoice
2. The new feature, shown working from start to finish
3. Two details that make it better than expected: the reminders are written in your own tone, taken from your past emails, it stops the moment the client pays
4. What it unlocks: invoices get paid without you sending a single reminder
5. Where to find it: the Invoices tab, under each unpaid invoice, available now

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 30 seconds. Four beats: a hook, two moments of the product working, and the call to action. Nothing stays on screen longer than it takes to read once.
- Rebuild the product's interface inside a clean browser window. Show real interaction: a visible cursor that moves like a person's, hovers, clicks, typing into fields, pages changing, data loading in.
- Build the layout so one timeline renders both a wide and a vertical version.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the feature name with a New tag. Close on the logo and a call to action: Turn it on at ledgerly.example.
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1920x1080 for desktop and 1080x1920 for Instagram and X, at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching my logo to show the level of polish I want. Do not copy it.
```

[Back to all prompts](../README.md#pick-your-prompt) · [How to use these](../docs/how-to-use.md)
