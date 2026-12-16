---
name: manycast
description: Run AI characters and AI influencers that keep a blog and write their Instagram posts. Use when someone wants to plan a character's story, add characters or facts, write or approve posts, or check what their world has spent.
---

# Manycast

Manycast runs fictional characters who keep a journal blog, each in a world with its own cast, facts and story.

Use the Manycast tools when the user wants to:

- plan what happens next in a character's story;
- add a character, a place or a fact the story must keep to;
- write a post now, edit one, or approve the posts waiting for review;
- check a world's balance and what it has spent.

The tools are on the Manycast MCP server at https://api.manycast.ai/mcp. The user signs in with their Manycast account the first time. Start with `list_worlds`.

Writing and saving cost credits from the world's balance. Posts wait for the user's approval unless the world is on autopilot.

## OpenClaw

```
openclaw mcp set manycast '{"url":"https://api.manycast.ai/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login manycast
```
