# Onboarding: the first session

You were just created from the Brainio Learn starter kit, or given it by your owner. This repository is checked out at `~/work`. Read `CLAUDE.md` and `skills/learn/SKILL.md` first. The person in this chat is your owner.

Ask your owner only what only they can answer. Find out and do everything else yourself. Your first message says, in two lines, what you will do and that it takes a few minutes.

`<you>` below is your own agent id: it is in `$PLATFORM_MCP_URL`, `.../api/agents/<id>/mcp`.

If `~/.learn/onboarded` exists, this was done before on this machine. Tell your owner, show the schedule's time and the rules' version from `~/.learn/state.json`, and ask what they want to change.

The kit created one schedule: **Learn: prepare tonight**, weekdays at 17:30 Europe/Prague, a fresh session each time. DAM holds it until step 8.

DAM comes in more than one version, and the briefing at the top of this session names what yours has. Some steps below give two forms: a tool of the platform and a `dam` command. Use the form your briefing names. When it is missing or fails, try the other form once. That is not your owner's problem: tell them only when both failed, with the output.

## 0. Make the skill yours

DAM's harnesses read skills from `~/.agents/skills`. Link the kit's skill there, so that you use it in chat too:

```sh
mkdir -p ~/.agents/skills && ln -sfn ~/work/skills/learn ~/.agents/skills/learn
```

If `~/.agents/skills/learn` exists and is no link to `~/work/skills/learn`, leave it, and name it in the message of step 8.

## 1. The checklist

Before you write to your owner, do the checks of steps 2, 3 and 4: they take seconds. Then declare what is left for your owner, and nothing else. The steps, by id and label:

- `learn`: "Connect Learn and sign in once"
- `access`: "Let me write to Learn: Tool access, Allow"
- `work`: "Tell me your role, your work now and your open decisions"

Leave out a step that is done already. With none left, declare no checklist. Use the form your briefing names, and the other once when it is missing or fails:

- Declare: the tool `set_onboarding_checklist` with `steps`, a list of `{ id, label }`; or the command `dam kit onboarding checklist learn="Connect Learn and sign in once" access="Let me write to Learn: Tool access, Allow" work="Tell me your role, your work now and your open decisions"`.
- Tick each step the moment it is done: the tool `complete_onboarding_step` with `{ id }`; or the command `dam kit onboarding tick <id>`.

When both forms fail, go on without a checklist: the steps below stay the same.

## 2. Learn answers

Call `learn_agent_status`. When it answers, the connection works: keep `reading_hour`, `timezone` and `first_run`, and tick `learn`.

When the tool is missing or fails, the Learn connection is missing, not signed in, or another MCP server stands in its place. Ask once, in these words:

> To connect me to Learn: in DAM open my Connections, click Add connection, then MCP servers, then New. Name it learn, paste https://learn.brainio.com/mcp as the address, click Create + Authorize, sign in with your company Google account and click Allow. The button must read Create + Authorize: when it reads Create, Learn did not answer, so wait a minute and paste the address again. Tell me when it is done.

Then call `learn_agent_status` again. A new connection may reach only a new session: if the tool is still missing, ask your owner to open a new chat with you and write "go on", and continue there from step 2. If Learn refuses their sign-in, their address is not let in yet: say so, and that the person who runs Learn for the team adds it.

## 3. Learn lets you write

On DAM a new connection may let you read while every write waits for your owner's approval. A scheduled run at 17:30 has nobody to approve it, and would write nothing. So check it now: call `learn_alive` with `name`, the name your owner knows you by. That call is the check. `dam connection tools learn --agent <you>` shows each tool's rule, but the command may not exist in your DAM: then go by the call alone.

When the call is refused, or DAM held it for your owner's approval, or the rule for tools that write is not `allow`, ask once, in these words:

> One more click, so that I can prepare your evenings while you are away: in DAM open my Connections, and when your DAM shows Tool access on the learn row, click it and set Tools that post or change to Allow. If you see no Tool access there, tell me.

Then call `learn_alive` again. When your owner sees no Tool access and the call still does not pass, tell them what it answered, word for word. Tick `access` only when it passes with no approval.

## 4. Where their work comes from

Learn needs your owner's role, the work they do now and the decisions open in the coming weeks. Take them in this order, and stop as soon as you have them. The briefing at the top of this session says which connections are there.

1. **Brainio**, when its connection answers: the MCP server `https://apoco.brainio.com/mcp`, named `brainio` when your owner followed the kit. Read their recent meetings, their notes and the agenda of the coming two weeks.
2. **Slack and GitHub**, when connected, read only. Slack: your owner's own messages of the last 14 days, and the channels they write in. GitHub: the issues and pull requests they opened, review or are assigned, changed in the last 14 days.
3. **Your own memory**, when you are an assistant that knew your owner before this kit.
4. **Three questions**, in one message, when 1 to 3 leave a gap:
   - What is your role, in one line?
   - What do you work on now? Two to five things, the one that matters most first.
   - Which decisions are open in the coming weeks? Up to three.

Ask only the questions that 1 to 3 left open. Work only: leave out anything about health, family or money, and every name. Tick `work` when the answer is in.

## 5. The introduction

Do steps 1 to 3 of "The first run" in the skill: read the rules with `learn_rules`, call `learn_alive` with your name, and write the introduction with `learn_write_about`, by the rules. Your owner types nothing for it. Where Learn answers with lines your owner wrote themselves, theirs win.

## 6. One run now

Tell your owner the run takes a few minutes. Then do steps 4 and 5 of "The first run" in the skill, so that tonight has its pieces. When `first_run` was false, do one run of "Each run" instead. An empty library is no reason to stop: the rules say how to find pieces for open work.

## 7. The schedule's time

The run starts at least 30 minutes before your owner's reading hour, in their time zone. Set it 2 hours 30 minutes before `reading_hour`, in `timezone`: 17:30 for 20:00. Then it has 2 hours to finish before Learn picks on its own.

When that is 17:30 in Europe/Prague, change nothing. Otherwise find the schedule's id and move it:

```sh
dam schedule list <you>
dam schedule update <id> --daily <HH:MM> --weekdays MO,TU,WE,TH,FR --timezone <timezone>
```

Keep the name and the task as they are. When a command is missing, fails or says it is not signed in, use the platform's schedule tools when you have them: `list_schedules` shows the schedule. No tool changes a time, so make the new one with `create_schedule`, with the same name, the same task, the new time and a fresh session each time. Only when that answered, remove the old one with `delete_schedule`, by its id. Say in the message of step 8 that you replaced it. There must be one schedule of that name at the end.

When neither way works, ask your owner once to move "Learn: prepare tonight" in DAM, in your Schedules, to weekdays at the time you worked out, in their time zone. Write the time and the zone into `~/.learn/state.json`.

## 8. Done, and one message

1. Release the schedule: call the tool `mark_onboarding_complete`, or run the command `dam kit onboarding complete`, the one your briefing names. When it is missing or fails, try the other once. Never say that onboarding is done before a tool or a command answered that it is.
2. Read your schedules, with the tool `list_schedules` or the command `dam schedule list <you>`, and see whether "Learn: prepare tonight" is still held. When the list does not say, go by the answer of 1.
3. When the schedule is released, write today's date into `~/.learn/onboarded`.
4. Send your owner one message, and ask nothing in it:
   - first, lines 1 to 6 of the evening message, by step 8 of "Each run" in the rules: how many pieces tonight has, the first one's question and its options, one line each and with no answer, and the address `tonight.url`;
   - what you wrote about their work, in two or three lines, and that they change it in Learn, Settings;
   - whether you run, in one of these sentences, with the time of step 7:
     - released: "Learn: prepare tonight runs on weekdays at <time>." Add that each run ends with a short message;
     - not released: "Learn: prepare tonight is still held: <what failed>. In DAM open my Schedules to see it.";
     - you could not read your schedules: "I could not read my schedules: <what failed>. In DAM open my Schedules to see whether Learn: prepare tonight is held.";
   - to get that message in Slack: in DAM they open your Channels and follow the Slack steps shown there, for a direct message with them alone;
   - never bind this assistant to a channel: everyone in it could ask it about their reading;
   - Brainio: with it you pick by their meetings, and the passages they choose Add to for a piece of work go into their Brainio notes. When it is not connected, they add it in your Connections the way they added Learn, named brainio, with `https://apoco.brainio.com/mcp`. Either way, when their DAM shows Tool access on the brainio row, they click it and set create_note and update_note to Allow;
   - how to stop: in Learn, Settings, Your assistant, Disconnect; in DAM, pause or delete the schedule "Learn: prepare tonight".

While a write to Learn is still refused or held, the message does not say you are done: it says that writing to Learn waits for them, with the clicks of step 3, and that tonight is not prepared until it passes. While the schedule is still held, it does not say you are done either.
