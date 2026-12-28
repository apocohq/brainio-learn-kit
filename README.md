# Brainio Learn starter kit

> Install Brainio Learn on yourself as described in https://raw.githubusercontent.com/apocohq/brainio-learn-kit/main/INSTALL.md

That sentence is all you paste into the chat of an assistant you have on DAM. It installs the rest itself.

Brainio Learn is where you read for your work, at `https://learn.brainio.com`: on the phone, the laptop and an e-ink reader. Each weekday evening it shows three pieces for the work you do now. Your assistant prepares them. This kit is the assistant's half: the connection to Learn, the skill, the schedule and the first session, in one step.

## Three ways in

**1. No assistant yet: Use this starter kit.** In DAM open Starter kits, click Import from link, paste `https://github.com/apocohq/brainio-learn-kit` and click Open kit. Under You'll set up, look at the Learn row: when it already shows a connection, DAM filled in one of yours, so switch it off first, unless it is Learn. Click Connect, then New. Name it `learn`, paste `https://learn.brainio.com/mcp` as the address, click Create + Authorize, sign in with your company Google account and click Allow. The button must read Create + Authorize: when it reads Create, Learn did not answer, so wait a minute and paste the address again. Then click Use this starter kit. The agent opens its first session, asks you only what it cannot find, and prepares tonight. It may ask for one more click, so that it can write while you are away: in its Connections, when your DAM shows Tool access on the learn row, click it and set Tools that post or change to Allow. The kit's page in DAM has an address of its own: a teammate can send you that one link instead.

**2. An assistant you have: the sentence above.** It installs the skill on itself, asks you once for the Learn connection, creates the schedule, does the first run and reports in one message.

**3. From the command line, where your DAM has `dam kit apply`.** DAM 0.3.3 does not: use the sentence there. Create the Learn connection first, with the clicks of way 1 under Settings, Connections. Then:

```sh
dam kit show https://github.com/apocohq/brainio-learn-kit
dam kit apply <agent> https://github.com/apocohq/brainio-learn-kit --commit <the commit it printed> --connection learn
```

DAM refuses `apply`, and changes nothing, when the agent has a kit already, or when its `~/work` folder is not empty: the kit checks itself out there. Use the sentence then.

## What the kit sets up

| Piece | What it is |
|---|---|
| Learn connection, required | The MCP server `https://learn.brainio.com/mcp`. You sign in once; the agent never holds a token. A new connection may ask before each write: when your DAM shows Tool access on the learn row, you set it to Allow once. |
| Brainio, optional | The MCP server `https://apoco.brainio.com/mcp`, for a team that uses Brainio. The agent reads your meetings, notes and agenda there first. It writes one thing there: a note for each passage you choose Add to in Learn. Add it once the agent exists, in its Connections, the way you added Learn, named `brainio`, and when your DAM shows Tool access on the brainio row, set `create_note` and `update_note` to Allow. Without it, those passages come in the evening message. |
| Slack, optional | Read only: your own messages and your channels, to learn what you work on now. It posts nothing. |
| GitHub, optional | Read only: the issues and pull requests you opened, review or are assigned. It posts nothing. |
| Schedule | "Learn: prepare tonight", weekdays, a fresh session each time. The first session moves it to 2 hours 30 minutes before your reading hour. |
| Network rule | `learn.brainio.com`, allowed. |
| Skill | `skills/learn`: prepare tonight, answer from your reading in chat, bring the passages you keep back to your work. |
| Evening message | Each run ends with a short message in DAM. To get it in Slack, in DAM open the assistant's Channels and follow the Slack steps shown there, for a direct message with you alone. Never bind the agent to a channel: everyone in it could ask about your reading. |

**Read against:** the code of DAM 0.3.3 (Apoco's build `0.3.3-apoco.7`) and of the newest DAM, on 28 December 2026. The two differ in how the agent marks onboarding complete, in Tool access, and in some `dam` commands; the texts give both forms.

**Not tested yet:** the kit's clicks on either DAM, the Brainio connection from an assistant on DAM, and the `codex` and `bob` harnesses. Learn works without Brainio.

The rules of the job are not in this kit. The agent reads them from Learn with the tool `learn_rules`, so a change to them needs no kit update.

## Files

- `kit.yaml`: what DAM sets up before the first session.
- `CLAUDE.md`: who the agent is, what it reads and writes, what it never does. `AGENTS.md` points every harness at it.
- `ONBOARDING.md`: the first session, step by step.
- `INSTALL.md`: the same for an assistant you have.
- `skills/learn/SKILL.md`: the skill.
- `VERSION` and `CHANGELOG.md`: what changed in each version.

## How to stop

In Learn, Settings, Your assistant, Disconnect. In DAM, pause or delete the schedule "Learn: prepare tonight", or delete the agent.
