---
title: 61k tokens before the first word: what facet cuts
description: the terminal sends the model a coding prompt, MCP, plugins and the skill list on every turn, even for a "hi". how I measured it and what facet takes out of the way without losing what matters
date: 2026-12-14
---

# 61k tokens before the first word: what facet cuts

## tl;dr

subscription plans (Claude Max, ChatGPT Plus, Google AI Pro) don't bill per token, but they have limits. and the model gets the **whole context** on every turn, not just what you typed. in my terminal, with my config, that was **~61,500 tokens before the first word of the conversation**. [facet](https://facet.di0rio.dev), the app I built to use several agents in one window, runs each one's official CLI and cuts what isn't used: in Chat mode the fixed context dropped to **~1,900 tokens**, and in Code mode a big task cost **US$ 0.53 against US$ 1.28** in the terminal.

## what goes along with your question

every message carries:

- the tool's system prompt. Claude Code's is long, because it's built for coding;
- the description of every available tool (Bash, Edit, Read and the rest);
- everything in your global config: plugins, MCP servers, the skill list, subagents.

the prompt cache helps, because from the second turn on that block is read from the cache. but cache reads count against the plan's limit too. in a 30-turn conversation, the fixed context alone adds up to **~1.8 million tokens re-read** in the terminal.

for a conversation, almost none of that is used. for coding, the tools are needed, but the rest of the config usually isn't.

## why not call the API directly

the obvious way to control the context would be to call the API and build the prompt by hand. you can't: since February 2026, Anthropic's terms say the login of the Free/Pro/Max plans can only be used in Claude Code and Claude.ai.

so facet runs the official CLI as a child process (`claude -p` with `stream-json`; the other agents over ACP) and controls the context **through the CLI's own flags**. the one using the plan is always the official tool.

## Chat mode: take almost everything out

real Claude CLI, Opus, short prompts. "written" and "read" are cache tokens:

| | terminal (`claude`) | facet, Chat mode |
| --- | --- | --- |
| 1st turn, written | 61,470 | 1,862 |
| 2nd turn, read | 61,470 | 1,190 |
| restart with `--resume`, rewritten | 29,853 | 19 |
| 1st turn cost, at API prices | US$ 0.487 | US$ 0.016 |

what facet passes to `claude` in Chat:

```text
--strict-mcp-config --setting-sources project --disable-slash-commands --tools ""
```

that is: no global config, no coding tools, and a short fixed system prompt in place of the coding one. and the prompt doesn't change from one turn to the next, so the cache is never thrown away.

## Code mode: cut only what weighs for nothing

here the tools are needed, so the comparison is fair: the same Claude, the same coding tools, the same repository. what "lean Code" cuts, read from Claude's `init` event:

| | default config | lean Code |
| --- | --- | --- |
| tools | 59 | 30 |
| MCP servers | 5 | 0 (you pick which come in) |
| skills listed in context | 115 | 22 |
| plugins | 7 | 4 |

still there: every coding tool, the project's and the global `CLAUDE.md`, subagents, and skills, which come in when you call them with `/` instead of being listed on every turn.

on a big task (Sonnet, three prompts: refactor into modules, add 4 commands with tests, add filters and review):

| how it ran | cost | finished? |
| --- | --- | --- |
| terminal, default config | US$ 1.28 | no, a subagent was still running |
| facet, with subagents | US$ 0.74 | no, same |
| facet, without subagents | **US$ 0.53** | yes, 20 tests passing |

the gap between facet's two rows comes from subagents: each one starts from scratch and writes its own prompt and tools into the cache again (a single one wrote 41k to 66k tokens). I still left them on by default, because with the subagent on a cheaper model it pays off. anyone who wants to save turns it off in settings.

## command output is context too

when the agent runs a command, the whole output becomes context. facet ships with [rtk-oss](https://github.com/rtk-ai/rtk), which summarizes the output before the model reads it. a `git status` in a new repo becomes two lines:

```text
* No commits yet on master
?? a.txt
```

## what I learned

- **the cost is where nobody looks.** what you type is small next to the fixed context, re-read on every turn;
- **measure with the model's own `usage`.** every number here comes from Claude's stream-json and transcripts, not from an estimate. and they depend on each person's config: with fewer plugins and MCP servers, the gap is smaller;
- **the cache only helps if the prompt doesn't change.** anything that varies at the start of the prompt (a date, a time, a counter) throws the cache away on every turn.

the full method and the other agents' numbers are in the repo's [`docs/COMPARATIVO.md`](https://github.com/di0rio/facet/blob/main/docs/COMPARATIVO.md).
