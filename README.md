# handoff-for-any-ai

When an AI chat gets too long or hits its limit, this skill makes a short handoff so a new chat can carry on. It keeps your goal, decisions (in your own words, with your reasons), lessons, open questions and next steps.

It is one plain text file, so you can use it with whichever AI you like.

**[Download the zip](https://github.com/sg61300/handoff-for-any-ai/raw/main/handoff-for-any-ai.zip)** or [read the skill](handoff-for-any-ai/SKILL.md).

## In a chat (ChatGPT, Gemini, Claude or any other LLM)

1. Attach `SKILL.md` to the chat you want to continue later.
2. Say: "Follow this file to make a handoff. Next session is for: [what you'll do next]."
3. Read the handoff, fix anything wrong and save it.
4. Paste it into a new chat and say: "Continue from this."

## In Claude Code

1. Copy the `handoff-for-any-ai` folder into your `.claude/skills` folder.
2. Type `/handoff-for-any-ai` when you want to stop.
3. The first time, it asks whether you want a full project notes folder or one file per session, and where to save it.

## Good to know

- An AI suggestion goes in only if you agreed to it, and it is labelled.
- It's told to leave out passwords, keys and emails, but check before you share a handoff.
- AI can still add things you never said, so read it first.

## Credit

Built on the handoff idea from [Matt Pocock's skills](https://github.com/mattpocock/skills).
