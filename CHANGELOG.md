# Changelog

What changed in each version of the kit, and what an agent made from an earlier version does when it takes the update. The newest version comes first. `VERSION` holds the current one.

## 0.1.3, 28 December 2026

- The kit works on DAM 0.3.3 as well as on the newest. The checklist and the release of the schedule name the platform's tools beside the `dam` commands, and the agent tries the other form once when one is missing or fails.
- The agent reads its schedules after the release, and its closing message says whether the evening schedule runs or is still held.
- Where DAM cannot move a schedule, the agent replaces it, or asks its owner once to move it.
- Tool access is named only for a DAM that shows it. The Slack steps are the ones DAM shows under Channels.
- The note of the Learn row warns of two traps: a connection DAM filled in by itself, and a button that reads Create in place of Create + Authorize.

**Update:** when the schedule "Learn: prepare tonight" is still held, do step 8 of `ONBOARDING.md`, points 1 to 3, and tell your owner. Otherwise nothing to do.

## 0.1.2, 27 December 2026

- The first message changed, in `ONBOARDING.md` and `INSTALL.md`, and so did the evening message: both start with tonight, how many pieces, the first one's question with its options, and the address, in the shape the rules give.

**Update:** call `learn_rules` and write its text and version to `~/.learn`; nothing else to do.

## 0.1.1, 27 December 2026

- The texts name the places and buttons in Learn as its screens do now: Your assistant, Copy the sentence, Connect another.

**Update:** nothing to do.

## 0.1.0, 22 December 2026

The first version.

- The Learn connection, required, with Brainio, Slack and GitHub as optional sources of the owner's work. Slack and GitHub are read only.
- The skill `learn`: prepare tonight by the rules Learn answers, answer from the owner's reading in chat, and returns.
- Returns go into Brainio by the rules when it is connected, and into the evening message when it is not. Nothing else is written to Brainio.
- The schedule "Learn: prepare tonight", weekdays, timed in the first session to 2 hours 30 minutes before the reading hour. It is the only schedule: no hourly check.
- The first session in `ONBOARDING.md`. It asks the owner once to set Learn's Tool access to Allow, because on DAM a new connection only reads until then, and says how to get the evening message in a Slack direct message.
- `INSTALL.md` for an assistant that exists.

**Update:** nothing to do.
