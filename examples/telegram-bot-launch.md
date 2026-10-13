# Example: a 60 second launch video for a Telegram bot

A chat bot, a launch video, wide and vertical, 60 seconds.

Built from the [launch video](../prompts/by-goal/launch-video.md) prompt. The product is made up, so you can see what a fully filled-in prompt looks like.

```text
You are my motion designer. Make a launch video for Postbox, a Telegram bot that turns a messy group chat into a daily summary for busy community managers.

You have access to this repo. Before designing anything, read it so the video shows the real product:
- every command the bot answers and the handler behind it
- the exact message templates, buttons and menus the bot sends. Do not invent copy
- the order a new user meets them, starting from the very first message
- the brand: name, avatar, colours. Use them everywhere

This is the video people see on launch day, so it has to explain the product to someone who has never heard of it.
1. Open on the problem in one line: "I was away for a day and came back to 2,000 unread messages"
2. Reveal the product and what it is in one line
3. /summary, which sends the day's key points in one message, shown working
4. /mentions, which lists every message that needs my reply, shown working
5. the 8am digest that arrives on its own as a notification, shown working
6. The payoff: a five minute morning catch-up instead of an hour of scrolling

How to build it:
- Use Remotion (React), so every frame is code and it renders to MP4 with no extra installs.
- The whole video is 60 seconds. That is about eight seconds per feature, with a short open and close. Before writing any animation, decide how many seconds each part gets and show me the plan.
- Rebuild the conversation inside a phone frame, styled like Telegram. Show real interaction: the user typing a command, a typing indicator, the bot's reply arriving, buttons being pressed, a notification sliding in.
- Build the layout so one timeline renders both a wide and a vertical version.
- Move the camera. Push in on what matters, pull back between steps.
- Put a short caption with each step: a number, a label, a headline, one supporting line. Large enough to read on a phone.
- Open on the problem line, not on the logo. Close on the logo, what the product does in three words, and a call to action: Add Postbox to your group at postbox.example.
- Make the very first frame a finished cover image, because most apps use it as the thumbnail.

Sound:
- Write an original soundtrack in code so there is nothing to license. Pick a tempo and start every section on a bar, so cuts land on the beat.
- Add interface sounds: taps, typing, send, incoming message, notification. Time them from the same file that times the visuals, so they can never drift apart.

Quality:
- Render review frames of every scene and check them yourself before the final export. Fix anything cropped, overlapping or too small to read.
- Export 1920x1080 for desktop and 1080x1920 for Instagram and X, at high quality so it survives compression.
- Use example data for any numbers and tell me which ones are examples. Never show private data: no keys, no real users, no real accounts.

Use your best motion design judgement throughout. I'm attaching a reference video to show the level of polish I want. Do not copy it.
```

[Back to all prompts](../README.md#pick-your-prompt) · [How to use these](../docs/how-to-use.md)
