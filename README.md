# SHOT CALLER

**Stretch your Claude usage limits without lowering quality.**

Most of a long Claude session is spent on work that doesn't need the most expensive model: searching files, reading
logs, typing out code from a plan that's already decided. SHOT CALLER makes the chat the one calling the shots. It sizes each
job, does small things itself, and hands each big piece to the cheapest helper that can do it well:

| Helper | Model | Effort | Does |
|---|---|---|---|
| Planner | Fable (Opus if Fable isn't available) | high | The hard thinking on large jobs: design, unclear bugs, high stakes |
| Coder | Sonnet | medium | Writes code, tests and documents from the plan |
| Scout | Haiku | lowest | Searches, reads, summarizes, formats |
| Reviewer | Opus (Fable for high-stakes work) | medium | Checks the finished change against the plan |

Then it checks the result before you see it, and ends with a receipt showing which model did what.

## Why it's different

- **Works in the Claude app (chats and Projects) and in Claude Code.** One plain skill file, no extra fields that
  break uploads, plus a Claude Code plugin with ready-made helper agents.
- **Fable plans; it doesn't type.** The most expensive model is used only where a wrong turn would cost the most.
- **No extra API key or outside service.** It runs on your own Claude plan.
- **Quality is checked, not assumed.** Every medium or large job ends with checks and a review of the change. A
  failed check is retried one model up (Haiku → Sonnet → Opus → Fable), never on the same model.
- **It doesn't hand off small jobs.** A helper starts from nothing, so on small tasks handing off costs more than it
  saves. SHOT CALLER does those itself.
- **It writes the plan once.** Helpers read one plan instead of each exploring your project on their own.
- **It looks things up before asking you.** Memory, past chats, connected accounts and files come first; every
  question sent back to you costs a full extra turn.
- **Honest receipts.** It shows which model did each step and never invents savings numbers.

## Install

### Claude app (chats and Projects)

1. Zip the `skills/shot-caller` folder (the folder name must stay `shot-caller`, matching the skill's name).
2. In Claude, go to **Customize → Skills**, click **+**, then **Create skill → Upload a skill**, and upload the zip.
   Skills need **Code execution and file creation** turned on in **Settings → Capabilities**.
3. In any chat or Project, say `/shot-caller` or "shot caller this", followed by your task.

Skills you add to your Claude account also load in Claude Code when you sign in with the same account.

The skill needs a chat that can start helper agents (the Agent tool). Where there isn't one, SHOT CALLER does the work
itself and tells you which model to switch the chat to for each phase.

### Claude Code

```
/plugin marketplace add nathanmcdonaldj-hub/shot-caller
/plugin install shot-caller@shot-caller
```

This adds the skill and four helper agents (`sc-planner`, `sc-coder`, `sc-scout`, `sc-reviewer`), each with its own
model and effort level. Tip: Claude Code's `/usage` shows how much of your usage went to subagents and skills.

## Getting the most out of it

- **Keep the chat itself on Opus (or Sonnet), not Fable.** Every message in the chat runs on the chat's model; SHOT
  CALLER calls Fable only for the planning and the high-stakes review.
- **Switch models between phases, not in the middle.** A switch makes the next reply re-read the whole conversation
  without its saved shortcut.
- **Start a new chat between unrelated tasks.** Every earlier message is resent with every new one.
- **Say what you want.** "No helpers", "use Fable for everything" or "plan on Opus" always overrides the defaults.

## Example receipt

```
Shot Caller receipt
- Size: Large
- Plan: fable (high)
- Build: sonnet (medium), 1 retry on opus after a failed test
- Search: haiku x2
- Review: opus (medium), passed
- Done by the chat itself: sizing, final check
```

## Limits

- It can't change the chat's own model; only you can. It can only choose the model of the helpers it starts.
- Each helper's work counts toward the same usage limits as your chat. The savings come from using cheaper models for
  big chunks, not from free work.
- How much you save depends on your plan and how it counts each model. Compare your usage before and after a week of
  real work.

## Files

```
skills/shot-caller/SKILL.md      the skill (works in the Claude app and Claude Code)
agents/sc-*.md                 Claude Code helper agents with their model and effort
.claude-plugin/                Claude Code plugin and marketplace files
```

## License

MIT. See [LICENSE](LICENSE).
