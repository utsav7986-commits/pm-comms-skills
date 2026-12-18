# PM Comms skills pack

**Fifteen AI skills that help you write like a good product manager: PRDs, AI PRDs, updates, reviews and stories.**
Free. No coding. Works in the free [OpenCode](https://opencode.ai/download) desktop app.

> Built for **Airtribe's PM Launchpad** program, for Week 6: *Effective Communication as a PM*. Free for anyone to use.

---

## Who is it for?

- **People learning product management**, and anyone moving into a PM role from engineering, ops, sales, design or elsewhere.
- **Working PMs** who want a second reader before they hit send.
- You **don't** need to know how to code, and you don't need a paid AI account.

## What does it do?

Each skill is a small coach. It **asks you a few questions**, then **drafts or reviews** your document against a proven template, and shows you the **top 3 fixes**.

It does not write your PRD for you behind your back. You do the thinking; the AI is a second reader. It asks before it rewrites anything, and it marks anything it made up as **[assumption]**.

---

## Quick start (about 10 minutes)

1. **Install OpenCode** (free): https://opencode.ai/download, the desktop app for Mac or Windows.
2. **Download this pack**: click the green **Code** button above, then **Download ZIP**. Unzip it.
   *(Direct link: https://github.com/utsav7986-commits/pm-comms-skills/archive/refs/heads/main.zip)*
3. **Open the folder in OpenCode**: choose *Open project* and pick the unzipped folder (`pm-comms-skills-main`).
4. **Type `@prd`** in the chat box, paste your PRD, and press Enter.

That's it. Step-by-step help, and fixes for common problems, are in **[SETUP.md](SETUP.md)**.

---

## The fifteen skills

### Write and review PRDs

| Type this | Use it when | Try saying |
|---|---|---|
| `@prd` | You have a PRD draft, or need to write one | `@prd` + paste your PRD · or `@prd help me write one` |
| `@ai-prd` | Your product is an AI agent or assistant | `@ai-prd upgrade this PRD` + paste it |

### Everyday messages

| Type this | Use it when | Try saying |
|---|---|---|
| `@comms-check` | Before you send anything important | `@comms-check` + paste your message |
| `@audience-rewrite` | One message, several readers | `@audience-rewrite for engineering and leadership:` + your message |
| `@progress-update` | Your weekly status update | `@progress-update we're delayed by a week because...` |
| `@launch-update` | You're announcing a launch | `@launch-update we just shipped...` |
| `@incident-update` | Something is broken in production | `@incident-update checkout is failing for some users` |
| `@stakeholder-ask` | You need help or a yes from another team | `@stakeholder-ask I need legal to review...` |
| `@one-on-one` | You have a 1:1 with your manager | `@one-on-one my 1:1 is tomorrow` |
| `@star-story` | Interview, review or "tell me about a time" | `@star-story help me tell the story of my last project` |

### Bigger documents

| Type this | Use it when | Try saying |
|---|---|---|
| `@qbr` | Quarterly review for leadership or a customer | `@qbr our goal was... we got...` |
| `@data-story` | You have numbers and need a decision | `@data-story` + paste your findings |
| `@sales-enablement` | Briefing sales or partners | `@sales-enablement feature:... customer:...` |
| `@customer-roadmap` | Sharing direction with customers | `@customer-roadmap` + paste your internal roadmap |
| `@project-wiki` | Starting a project, one source of truth | `@project-wiki project:... team:...` |

**Start with `@prd`.** In class we write a PRD on Day 1 and turn it into an AI PRD with `@ai-prd` on Day 2.

---

## See it working

Real outputs from OpenCode's free model are in [`examples/test-runs/`](examples/test-runs/):
- `@prd` reviewing a weak movie-ticket PRD: verdict per heading, top 3 fixes, one sharp question.
- `@ai-prd` upgrading the Muse dinner PRD: four checks, never-without-a-yes rules, memory, test cases.
- `@comms-check` on a vague Slack message: five checks, top 3 fixes.
- `@data-story` on checkout numbers: headline, limits, recommendation.

Worked examples you can copy: [`examples/muse-dinner-prd.md`](examples/muse-dinner-prd.md) and [`examples/muse-dinner-ai-prd.md`](examples/muse-dinner-ai-prd.md). Muse examples are illustrative, written for class, and are not Meta's documents.

---

## How it works (for the curious)

- Each skill is one plain-English instruction file: `.opencode/skills/<name>/SKILL.md`. Open one and read it; that's all the "code" there is.
- OpenCode finds skills in the `.opencode/skills/` folder of the project you open. Typing `@name` loads that skill.
- The `.opencode` folder is hidden on Mac and Windows. Don't delete or rename it.
- **Using Claude Code instead?** Copy the skill folders into `~/.claude/skills/`. They work there too.

## Questions

- **Is it free?** Yes. OpenCode has free models; the skills are free.
- **Is my document sent anywhere?** Your text goes to whichever AI model you pick in OpenCode, like any AI chat. Don't paste anything confidential from work.
- **Can I change a skill?** Yes. Edit its `SKILL.md` in any text editor. Make it yours.
