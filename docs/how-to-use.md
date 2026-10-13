# How to use these prompts

## What you need

- **A coding agent that can read your files and run commands.** These prompts were written for and tested with [Claude Code](https://claude.com/claude-code). They do not use anything specific to it, so other agents that can read a project and run commands (Cursor, Codex, Gemini CLI, Windsurf and similar) should work too.
- **Node.js installed.** The video is built with [Remotion](https://www.remotion.dev), which runs on Node.
- **Your project on your machine.** The agent reads your real screens and words from it.

No video editor, no stock footage and no stock music.

## Steps

1. **Pick a prompt.** Start with the [master prompt](../prompts/master-prompt.md), or choose one from the [list](../README.md#pick-your-prompt) by shape, length, product type or goal.
2. **Fill in the brackets.** Everything in `[SQUARE BRACKETS]` is yours to replace. The walkthrough steps matter most. "Open the dashboard and create a project" gives a better video than "show the dashboard".
3. **Open your agent inside your project folder** and paste the prompt.
4. **Attach a reference** if you have one: your logo, or a video whose level of polish you like.
5. **Read the plan.** The agent should tell you how many seconds each part gets before it animates anything. Fix the plan now. It is the cheapest moment to change your mind.
6. **Let it build and render.** It will create a small video project next to your code, check its own frames, and export an MP4.
7. **Give feedback** the way you would to a designer. The [follow-up prompts](../prompts/follow-ups.md) cover the usual requests.

## Combining prompts

Each prompt changes one thing from the master prompt: the shape, the length, the product type or the goal. To combine them, take the prompt closest to what you want and swap in lines from another.

For example, for a 15 second vertical ad for a chat bot, start from the [paid ad](../prompts/by-goal/paid-ad.md) prompt and replace its "You have access to this repo" block and its "Rebuild the product's interface" line with the ones from the [chat bot](../prompts/by-product/chat-bot.md) prompt.

To change the look, add a [style block](../prompts/styles.md).

## If your assistant cannot read your code

Use the [no code access](../prompts/by-product/no-repo.md) prompt and attach screenshots or a screen recording.

With a chat assistant that cannot run commands, it will hand you the project files instead of a finished video. You then run them yourself:

```bash
npm install
```

```bash
npx remotion render
```

The assistant should tell you the exact commands for the project it wrote. If it does not, ask: "give me the exact commands to install and render this".

## What to expect

- The first render is a draft. Two or three rounds of feedback is normal.
- Rendering takes a few minutes for a short video and longer for 4K or long videos.
- Numbers shown in the video are examples unless you supply real ones. The prompt asks the agent to tell you which are which. Check before you post.

## Keeping private things private

Every prompt ends with a rule that no keys, real users or real accounts may appear in the video. Still, watch the final video once with that in mind before you publish it. You are the last check.

## A note on Remotion's licence

Remotion is free for individuals and small teams and needs a paid licence for larger companies. Read [their licence](https://www.remotion.dev/docs/license) to see which applies to you. This repo is not affiliated with Remotion.

[Back to the README](../README.md)
