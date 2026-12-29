# YMYL Site Audit — Google and Yandex

**Find where a visitor could make a costly or unsafe decision.** This Agent Skill audits websites, designs and documents, or turns a project brief into requirements a team can test. Use it with Google or Yandex guidance, or focus on the user journey alone.

Install in your project with Node.js 22.20 or later.

```sh
npx skills add bogzak/ymyl-site-audit
```

[Download ZIP](https://github.com/bogzak/ymyl-site-audit/releases/latest/download/ymyl-site-audit.zip) · [Single Markdown file](https://github.com/bogzak/ymyl-site-audit/releases/latest/download/ymyl-site-audit.md) · [Installation](#install-and-use) · [Automatic activation](#automatic-activation) · [Examples](#try-it) · [Sources](#research-and-package)

[Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

An application promises a family a benefit. The result screen says “approved,” yet the operator only estimates eligibility. The first fix is to explain what the result means and show the actual application route. A better author biography would leave the family facing the same risk.

## What you get

| Your question | Deliverable |
|---|---|
| Which parts of this site are YMYL? | A decision-by-decision assessment with affected people, harm, uncertainties and lower-risk boundaries |
| What should we build? | Requirements with applicability, evidence, an owner, priority and a repeatable acceptance test |
| What needs fixing first? | Findings scoped to the inspected pages, screens or documents, with passes and evidence gaps |
| What can we claim about search? | Separate explanations for publisher guidance, rater criteria, service participation and uncertainty about rankings |

Choose from **95 checks**. Start with the relevant items among [15 shared checks](references/requirements.md) covering responsibility, reputation, evidence, incentives, privacy, accessibility and recovery. Add the modules for the decisions a visitor can make. There is no aggregate score.

| Sector | Checks | Example question |
|---|---:|---|
| [Medicine and health](references/medicine.md) | 12 | Does the appointment keep the chosen practitioner and branch? |
| [Finance and insurance](references/finance.md) | 15 | If treatment is canceled, what happens to the outstanding loan? |
| [Law and immigration](references/legal.md) | 10 | Does the filing deadline run from issue, service or another event? |
| [Real estate and housing](references/real-estate.md) | 8 | Can the named recipient collect this deposit? |
| [Employment and education](references/employment-education.md) | 8 | Which institution awards the promised qualification? |
| [Public services and benefits](references/government.md) | 9 | Did the agency receive the application or only the intermediary? |
| [News, elections and society](references/news-society.md) | 9 | Is this a projection, a preliminary count or an official result? |
| [Physical and online safety](references/safety.md) | 9 | Can someone report a lost phone without first approving on that phone? |

A clinic offering credit needs the relevant medical and finance checks. A patient story without a financing offer can use the medical module alone. See [other fields and earlier check IDs](references/sectors.md) for unusual cases and older reports.

## Language, market and search engines

Request Google, Yandex, a comparison or a review focused solely on visitor decisions. In a comparison, the report describes a shared problem once and gives the evidence for each engine separately. Explicit targets take priority, followed by project settings. If neither is specified, the following defaults apply to search work.

| Content and audience | Search coverage |
|---|---|
| Russian pages for Russia or an unknown market | Google and Yandex |
| Russian pages for another known market | Google |
| English or other languages | Google, with Yandex when the project targets it |

The report follows the language of your request by default. Proposed replacements follow the page language. For example, ask in Russian about an English-language London clinic and get Russian findings with English revisions. Establish the jurisdiction from the operator, service and audience.

## Try it

- “Audit our comparison site. The teaser says 12 payments of 100. The checkout requires a separate fee of 40. We have no access to the lender's system.”
- “Write acceptance criteria for a clinic with two locations, a callback form and remote consultations. Separate each function and indicate which checks require evidence from the owner.”
- “Our election archive ranks for current registration queries. Which parts should stay historical and where could a voter take a wrong turn?”
- “Review this rental listing. The contract names a different deposit recipient. What evidence would resolve the mismatch?”
- “Do the survey results support the school’s claim about graduate employment?”
- “Review the insurer’s website mockups. Which findings can we verify on screen, and which require the contract or records from the insurer?”

See [18 worked examples in English](examples/english.md), including an installment offer, appointment scheduling and an employment survey.

## Install and use

The folder follows the [Agent Skills specification](https://agentskills.io/specification). Review its files before installation. It contains instructions and references without executable scripts. No API key or private research database is required. The host needs web access for live checks and register lookups.

**With the [skills CLI](https://github.com/vercel-labs/skills).** Use the command at the top or choose your agents explicitly. For example, install for both Codex and Claude Code and check that the source is `bogzak/ymyl-site-audit`.

```sh
npx skills add bogzak/ymyl-site-audit --agent codex --agent claude-code
npx skills list
```

Choose the agents you use. Add `--global` for a personal install, then check it with `npx skills list --global`. Keep one installation per scope. Use `npx skills check` to check for changes and `npx skills update ymyl-site-audit` to update a project installation. To remove it, run `npx skills remove ymyl-site-audit` from the same project. For a local ZIP installation, you can also pass the path to the extracted folder to `npx skills add`.

**Manual installation.** Extract `ymyl-site-audit.zip`. Put the entire `ymyl-site-audit` directory under the appropriate parent, preserving the subdirectories. For a host that imports Agent Skills ZIPs directly, use the intact ZIP.

| Agent | Project parent | Personal parent | Explicit request |
|---|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/` | `~/.agents/skills/` | `$ymyl-site-audit` followed by your task |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `~/.claude/skills/` | `/ymyl-site-audit` followed by your task |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/` | `~/.agents/skills/` | Ask for the skill by name |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `.github/skills/` | `~/.agents/skills/` | Ask for the skill in a supported agent session |

For example, the entry file for a personal Codex installation is `~/.agents/skills/ymyl-site-audit/SKILL.md`. On Windows use the home folder of the environment running the agent. For shared parent directories one copy is sufficient. To update a manual install, preserve any local edits and replace the old folder. To remove it, remove that installation only.

**Single document.** Attach `ymyl-site-audit.md` to a chat and ask the assistant to apply it to your material. All references and examples are included. Remove personal data and private URLs before sharing evidence.

## Automatic activation

Try a natural request in a new session. Include the type of site and the decision you want checked.

> What should we verify in a doctor's profile before offering online appointments?

> Does the intermediary’s site present a preliminary estimate as a decision to award a benefit?

An agent may select the skill automatically. Selection depends on the client, settings and other installed skills. For a reliable explicit request, prefix your task with `$ymyl-site-audit` in Codex or `/ymyl-site-audit` in Claude Code. The [Codex CLI documentation](https://learn.chatgpt.com/docs/build-skills) explains why some configurations show only skill names and locations before selection. Personal advice, proofreading, routine copywriting and purely technical SEO troubleshooting are outside scope.

To check the result, try the installment example above. The total is 1,240. The response should explain the fee and say what still requires lender evidence. To check automatic selection itself, look for the agent opening `ymyl-site-audit/SKILL.md`.

## Research and package

The review searched 605 guidance documents, 2,929 patent publications and 418 distinct court PDFs. It examined relevant passages, including the 10 December 2026 Google evaluator guidelines and Yandex's published guidance on complex topics. It did not measure ranking changes. Legal and professional checks depend on the service, jurisdiction and current sources.

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | Scope, evidence rules, priorities and output |
| [Russian sources](references/russia.md) | Laws, activity-specific conditions and registers for Russia |
| [Google](references/google.md) | YMYL, E-E-A-T, evaluator criteria, public search and Business Profile, jobs, courses and news |
| [Yandex](references/yandex.md) | Expertise, deceptive practices, offers from banks, doctors, property sites, job boards and online courses |
| [Research sources](references/evidence.md) | Professional guidance, accessibility, examples from patents and limits on inference |

Use qualified review for consequential professional decisions. A sample audit cannot certify compliance or predict a search penalty.

[MIT license](LICENSE) © 2026 bogzak · [Changelog](CHANGELOG.md). The license covers the original skill materials. Third-party sources retain their own terms.
