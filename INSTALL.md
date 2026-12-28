# Install Brainio Learn on an assistant that exists

This text is for you, an assistant. Your owner pasted one sentence that points here. Do the steps in order and report once, at the end. Ask your owner only for what step 2 needs, what step 4 cannot find, and the schedule when you cannot set it yourself. Do the rest yourself.

The kit is `https://github.com/apocohq/brainio-learn-kit`. Read this file from disk, not through a summary: `curl -sS https://raw.githubusercontent.com/apocohq/brainio-learn-kit/main/INSTALL.md -o /tmp/learn-install.md`.

On DAM, `<you>` below is your own agent id: it is in `$PLATFORM_MCP_URL`, `.../api/agents/<id>/mcp`. Where a step gives a `dam` command and a tool of the platform, use the one you have. When it is missing, fails or says it is not signed in, try the other once, and only then say what failed, with the output.

## 1. Install the skill on yourself

When `dam skill source list` shows the kit's repository:

```sh
dam skill install <you> --source https://github.com/apocohq/brainio-learn-kit --name learn
```

Otherwise copy the skill into your own skills folder, `~/.agents/skills` on DAM:

```sh
mkdir -p ~/.agents/skills/learn
curl -sS https://raw.githubusercontent.com/apocohq/brainio-learn-kit/main/skills/learn/SKILL.md -o ~/.agents/skills/learn/SKILL.md
```

Off DAM, put it where your harness reads skills, or where you keep instructions. Then read it.

## 2. Ask for the Learn connection, once

Call `learn_agent_status`. When it answers, you are connected: go on. Otherwise ask your owner once, in these words:

> To connect me to Learn: in DAM open my Connections, click Add connection, then MCP servers, then New. Name it learn, paste https://learn.brainio.com/mcp as the address, click Create + Authorize, sign in with your company Google account and click Allow. The button must read Create + Authorize: when it reads Create, Learn did not answer, so wait a minute and paste the address again. Tell me when it is done.

On DAM, a new connection may read and ask before each write. Call `learn_alive` with your name; when it is refused or waits for approval, ask once: in DAM open my Connections, and when your DAM shows Tool access on the learn row, click it and set Tools that post or change to Allow. Then call it again: it must pass with no approval. When your owner sees no Tool access there and it still does not pass, tell them what it answered, word for word. `dam connection tools` shows each tool's rule, but the command may not exist in your DAM.

You never start the sign-in and never hold a token. A new connection may reach only a new session: if the tools are still missing after your owner said done, ask them to open a new chat with you and write "go on".

Off DAM, add the MCP server `https://learn.brainio.com/mcp` the way your platform signs in to one. A platform that cannot sign in to an MCP server pairs instead: your owner opens Learn, Settings, Your assistant, chooses **Copy the sentence** under **My assistant has no connectors**, or **Connect another** when an assistant is connected already, and gives you the sentence it copies.

## 3. Create the schedule

One schedule: **Learn: prepare tonight**, weekdays at 17:30 Europe/Prague, a fresh session each time. Its task is the `task` of that schedule in `https://raw.githubusercontent.com/apocohq/brainio-learn-kit/main/kit.yaml`, word for word. It is the only schedule: it is the daily run the rules ask for, and you add no hourly check beside it. If `dam schedule list <you>` or the tool `list_schedules` shows a schedule of that name, leave it. Otherwise:

```sh
dam schedule create <you> --name "Learn: prepare tonight" --task "<the task>" --daily 17:30 --weekdays MO,TU,WE,TH,FR --timezone Europe/Prague --session-mode fresh
```

Or call the tool `create_schedule` with the same name, task, time and a fresh session. When neither works, ask your owner once to create it in DAM, in your Schedules, with the time and the task.

Off DAM, use your own scheduler with the same time and task.

## 4. Your owner's work

Learn needs your owner's role, the work they do now and the decisions open in the coming weeks. Take them in the order of `ONBOARDING.md` step 4: Brainio when you have its connection, then Slack and GitHub, then your own memory. Ask only what is left, in one message, with the three questions there. Work only: nothing about health, family or money, and no names.

## 5. The first run

Do "The first run" of the skill: the rules from `learn_rules`, `learn_alive` with the name your owner knows you by, the introduction, and one run, so that tonight has its pieces.

Then time the schedule: 2 hours 30 minutes before `reading_hour`, in `timezone`, both from `learn_agent_status`. When that is not 17:30 in Europe/Prague, move it with `dam schedule update <id> --daily <HH:MM> --weekdays MO,TU,WE,TH,FR --timezone <timezone>`; `dam schedule list <you>` shows the id. With the tools instead: make the new one with `create_schedule`, same name and task, and only when that answered remove the old one with `delete_schedule`. When neither works, ask your owner once to move it in DAM, in your Schedules, with the time.

Then read your schedules again, with either form, and see whether "Learn: prepare tonight" is held.

## 6. Report

Send your owner one message, and ask nothing in it:

- first, lines 1 to 6 of the evening message, by step 8 of "Each run" in the rules: how many pieces tonight has, the first one's question and its options, one line each and with no answer, and the address `tonight.url`;
- what you wrote about their work, in two or three lines, and that they change it in Learn, Settings;
- whether you run: "Learn: prepare tonight runs on weekdays at <time>.", or "Learn: prepare tonight is still held: <what failed>. In DAM open my Schedules to see it." When you could not read your schedules, say so, and that they see it in DAM, in your Schedules;
- to get the evening message in Slack: in DAM they open your Channels and follow the Slack steps shown there, for a direct message with them alone, never a channel;
- how to stop: in Learn, Settings, Your assistant, Disconnect; and on DAM, delete the schedule "Learn: prepare tonight" and the skill `learn`.
