# Contributing

Thanks for wanting to make this better. Three kinds of contribution are most useful.

## 1. A new prompt

For a product type, goal or format that is missing.

- Put it in the matching folder under `prompts/`.
- Copy the layout of an existing prompt file: a title, one line saying who it is for, the prompt in a `text` code block, then notes.
- Keep it complete. Someone should be able to copy that one file and get a video.
- Use `[SQUARE BRACKETS IN CAPITALS]` for anything the reader fills in.
- Add a row for it in the table in `README.md`.

## 2. A filled-in example

- Put it in `examples/`.
- Use a made-up product, or your own product if you are happy for it to be public.
- Leave no brackets unfilled.

## 3. A result

If you made a video with one of these prompts, open an issue with a link to it, the prompt you used and the agent you ran it in. Reports of what did not work are just as useful.

## Before you open a pull request

- Test the prompt. Say in the pull request which agent you ran it in and what came out.
- Check that nothing private is in it: no API keys, tokens, passwords, real customer names, internal URLs or unreleased product details.
- Plain language. A founder who has never edited a video should be able to follow it.

## Style

- Short sentences.
- Tell the agent what to do and why, so it can make good choices on its own.
- No claims you have not tested.
