---
name: learn
description: >-
  Brainio Learn, where your owner reads for their work. Use it for three jobs.
  (1) Prepare tonight: on the schedule "Learn: prepare tonight" and in the first
  run, introduce your owner, write briefs, find pieces for open work and plan the
  evenings, by the rules the tool learn_rules answers. (2) Answer from your
  owner's own reading when they ask in chat, such as "what did I read or keep
  about pricing", "what should I read before Thursday's review" or "what is in
  my Learn tonight". (3) Bring the passages they kept back to their work:
  Learn's returns.
---

# Learn

Brainio Learn is where your owner reads for their work, at `https://learn.brainio.com`, on the phone, the laptop and an e-ink reader. Each weekday evening it shows three pieces. You prepare them. Learn keeps what your owner saves, answers and keeps; the thinking is yours.

You reach Learn through its MCP server at `https://learn.brainio.com/mcp`, the Learn connection. Your tool list may show each tool with the connection's name in front; this text names the tools without it.

## When to use it

- A run of the schedule "Learn: prepare tonight".
- The first run, when ONBOARDING.md or INSTALL.md sends you here, or when `learn_agent_status` answers `first_run: true`.
- Your owner asks about what they read, saved or kept, or what to read for a piece of their work.
- Your owner asks about a passage they kept for their work, or Learn has returns waiting.

## The rules

Call `learn_rules` and follow the text for the version it answers. Keep that version, and read again when `learn_agent_status` answers another.

A fresh session remembers nothing, so keep them on disk: the text in `~/.learn/rules.md`, the version in `~/.learn/state.json`.

## The first run

1. Call `learn_agent_status`. Read the rules.
2. Call `learn_alive` with `name`: the name your owner knows you by. Learn shows it in Settings, under Your assistant.
3. Introduce your owner by the rules, from what you know of their work. ONBOARDING.md step 4 says where that comes from.
4. Do the first run the rules describe, so that tonight has its pieces before the reading hour.
5. Write `~/.learn/state.json`: the rules' version, and every value the rules tell you to keep, such as the markers and the cursor.

## Each run

The schedule starts a fresh session each weekday, at least 30 minutes before your owner's reading hour. It is the daily run the rules ask for; add no hourly check.

1. Read `~/.learn/state.json` and `~/.learn/rules.md`. If either is missing, call `learn_rules` and start the values from empty.
2. Call `learn_agent_status`. If it fails, the Learn connection needs your owner: tell them once, with the clicks in ONBOARDING.md step 2, and stop.
3. If its `version` differs from yours, read the rules again first.
4. If it answers `first_run: true`, do the first run instead.
5. Do one run by the rules, and call `learn_alive`.
6. Write the new values to `~/.learn/state.json`.
7. End with the evening message.

When a write to Learn is refused, or waits for an approval nobody gives, stop writing and do not try again in a loop. Say in the evening message that Learn did not let you write, with the clicks: in DAM open my Connections, and when your DAM shows Tool access on the learn row, click it and set Tools that post or change to Allow. When your owner has told you that their DAM shows no Tool access, say what the call answered instead.

On DAM a run reaches `learn.brainio.com`, the hosts of your connections and the trusted hosts. Any other host waits for your owner's approval, and in a scheduled run nobody is there. So do not open article pages yourself: save a found piece by its `url` and Learn fetches the text. A piece you cannot judge from its search result is a piece you skip.

## When Brainio is connected

Brainio holds your owner's meetings, notes and agenda. Its connection is the MCP server `https://apoco.brainio.com/mcp`, named `brainio` when your owner followed the kit. When it answers:

- Read there before you pick: the coming meetings, and the decisions open in them.
- Write nothing there but returns, below.
- In a reason, name the meeting or the decision a piece serves by its title and date, such as "Pricing review, 14 January". Leave every person's name out.
- Never copy a transcript, or another person's words, into Learn.

## In chat: answer from their reading

Use the read tools Learn gives you:

- `reader_search_documents`: search the library by words;
- `reader_list_documents`: list pieces, by location or by date;
- `reader_get_document_details`: one piece, with its text when you need it;
- `reader_get_document_highlights`: the passages your owner kept from a piece;
- `reader_list_tags`: their tags;
- `learn_plan_inputs` with `week` set to the date `today` holds, such as `2026-12-07`: today's pieces are in `plan`. The `tonight` of `learn_agent_status` holds counts, the address and the piece tonight opens with.

Answer in a few lines. For each piece: its title, one line on why it answers the question, and its Learn address, `https://learn.brainio.com/#/read/<id>`. At most 5 pieces, the best first. Quote one kept passage at most, and keep it short. Never paste a whole piece, or more than three sentences of one, into the chat.

- "What did I read or keep about pricing": search, then read the highlights of the pieces that match.
- "What should I read before Thursday's review": search for that work; name up to three pieces. If none fits, say so; finding new pieces happens in a run, for open work, by the rules.
- "What is in my Learn tonight": today's pieces from `plan`, each with its title and address, the counts from `tonight`, and the link `https://learn.brainio.com/#/tonight`.

When your owner asks you to save a link and your tools include `learn_save_for_reader`, save it with that tool, by the rules. Otherwise say that saving goes through Learn for now: the browser extension, the share sheet on the phone, or Add at `https://learn.brainio.com/#/add`. On your own you save only pieces you found for open work, by the rules.

## Returns: what they kept, back to their work

In Learn your owner keeps a passage and chooses Add to for a piece of their work. Learn queues it as a return. Handle returns by the rules, with `learn_list_returns` and `learn_confirm_return`, in each run and when your owner asks.

With Brainio connected, deliver each return there by the rules: a note with `source_key`, then `delivered` with the note's address. Nothing else is ever written to Brainio. Without Brainio, or when its write is refused, put the passage in your evening message, with its work and its Learn link, and confirm it `failed` with the line "Connect Brainio to your assistant, then choose Try again."

## The evening message

End each scheduled run with one message to your owner. Its lines, their order and an example are in step 8 of "Each run" in the rules: follow them, 9 lines at most. This is what DAM adds:

- It is the run's last answer, in the run's session. When your channel tools list a direct message with your owner alone, post it there as well. Never post it where other people are.
- While a write to Learn is refused or held, say so in line 7. The clicks are in the section on each run, above.
- No text of a piece but the question and its options, as `tonight.first` gives them, and in line 7 a passage that "Returns" above puts there.

## What a search may never contain

Every web search leaves DAM for a search engine, in a run and in chat alike. A query names a subject and nothing else:

- no name of a person, a customer or a company;
- no figure: no price, amount, count or date of your owner's work;
- no sentence of your owner's own, and nothing copied from their Slack, GitHub or Learn;
- nothing about health, family or money.

Search "pricing a first pilot by the hours it saves", never the customer, the deal or the number.
