# Example: a wide walkthrough for a command line tool

A CLI, a product demo, 16:9, about 60 seconds.

Built from the [CLI or developer tool](../prompts/by-product/cli-tool.md) prompt. The product is made up, so you can see what a fully filled-in prompt looks like.

```text
You are my motion designer. Make a product demo video for shipit, a command line tool that deploys a side project with one command, for developers who do not want to learn infrastructure.

You have access to this repo. Before designing anything, read it so the video shows the real product:
- every command and flag, and the help text
- the real output each command prints, including colours, spinners and progress bars. Do not invent output
- the install command from the README
- the brand: name, logo, any colours used in the docs

Imagine you are a developer trying it for the first time. Walk through the product as they would:
1. install it with the one line install command
2. run shipit init inside an existing project and answer two questions
3. run shipit deploy and watch the progress output
4. run shipit logs to see the app running
5. run shipit rollback to undo a bad deploy in one step
6. a live URL printed in the terminal, in under a minute

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 60 seconds. That is about eight seconds per feature, with a short open and close. Before writing any animation, decide how many seconds each part gets and show me the plan.
- Rebuild a terminal window. Type each command one character at a time at a human pace, then let the real output stream in. Highlight the one line that matters in each step.
- Lay it out for a wide screen: the product on one side, the caption beside it, and use the width for camera moves.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the logo and tagline. Close on the logo, what the product does in three words, and a call to action: Install it from shipit.example.
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1920x1080 at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching my logo to show the level of polish I want. Do not copy it.
```

[Back to all prompts](../README.md#pick-your-prompt) · [How to use these](../docs/how-to-use.md)
