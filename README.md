<img src="brand/banner.png" alt="Tereza Kohutová. Marketing with AI agents I build myself: how they work, what they find, what I measure." width="100%">

I'm the only marketer for e-commerce and fintech brands in Czechia, Slovakia,
Poland and Germany. Most of the routine work, such as audits, translations and
checks, runs through Claude Code agents I wrote. I decide what goes out: none of
the agents can post, pay or launch anything.

<a href="https://www.linkedin.com/in/terezakohutova/"><img src="https://img.shields.io/badge/LinkedIn-in%2Fterezakohutova-D4F285?style=for-the-badge&labelColor=31006F" alt="LinkedIn: in/terezakohutova" /></a>

<img src="brand/section-pinned.png" alt="Start here" width="100%">

- [kocicka](https://github.com/terezakohutova/kocicka): A desktop cat in a wheelchair who sends you on a break every hour.
- [paid-ads-agent-playbook](https://github.com/terezakohutova/paid-ads-agent-playbook): Google Ads and Meta Ads audit agents, tested blind against a known answer.
- [claude-code-architecture-showcase](https://github.com/terezakohutova/claude-code-architecture-showcase): My real workspace with the company taken out: one rule per file, hooks that block, skills, scoped agents.

<img src="brand/divider-3.png" alt="" width="100%">

<img src="brand/section-collection.png" alt="The collection: 13 repos" width="100%">

Every repo here has tests and runs them in CI. Each one has a number, like an
object in a collection.

| Acc. No. | Repository | What it does | Checked by |
|---|---|---|---|
| 001 | [kocicka](https://github.com/terezakohutova/kocicka) | A desktop cat in a wheelchair who sends you on a break every hour | CI on Windows, macOS and Linux |
| 002 | [paid-ads-agent-playbook](https://github.com/terezakohutova/paid-ads-agent-playbook) | Google Ads and Meta Ads audit agents | Blind runs: 16 of 18 on Google, 12 of 12 on Meta |
| 003 | [claude-code-architecture-showcase](https://github.com/terezakohutova/claude-code-architecture-showcase) | My Claude Code workspace with the company taken out | 5 hooks, 133 tests, CI on Linux, macOS and Windows |
| 004 | [ai-marketing-playbook](https://github.com/terezakohutova/ai-marketing-playbook) | Five patterns for marketing operations, two shipped as agents | Answer keys, 3 of 3 blind runs per dataset |
| 005 | [website-builder-agent](https://github.com/terezakohutova/website-builder-agent) | A multi-language marketing site, from brief to go-live | A sample site and its QA report |
| 006 | [copy-langcheck](https://github.com/terezakohutova/copy-langcheck) | Spelling and grammar gate for copy in CZ, SK, PL, DE and EN | Fails on a mistake, and when it could not check |
| 007 | [rodopis-genealogy-agents](https://github.com/terezakohutova/rodopis-genealogy-agents) | 14 agents that research a family tree, deceased ancestors only | Every fact cited |
| 008 | [claude-code-token-audit](https://github.com/terezakohutova/claude-code-token-audit) | Which subagents waste tokens and why | Tests on synthetic logs |
| 009 | [claude-code-ops-dashboard](https://github.com/terezakohutova/claude-code-ops-dashboard) | One local page: decisions to approve, tasks, results, time per project | Sample data, tests |
| 010 | [claude-code-ads-transparency-playwright](https://github.com/terezakohutova/claude-code-ads-transparency-playwright) | Competitor ad counts from Google's Ads Transparency Center | Tests |
| 011 | [claude-code-safe-offload-to-drive](https://github.com/terezakohutova/claude-code-safe-offload-to-drive) | Delete a folder only after a verified cloud copy | Tests |
| 012 | [claude-code-two-way-git-backup](https://github.com/terezakohutova/claude-code-two-way-git-backup) | Git backup of a folder that a cloud agent also pushes to | Tests |
| 013 | [netlify-fail-closed-basic-auth](https://github.com/terezakohutova/netlify-fail-closed-basic-auth) | A Netlify password that keeps everyone out when it isn't set | Tests |

<img src="brand/divider-1.png" alt="" width="100%">

<img src="brand/section-rules.png" alt="Rules the agents follow" width="100%">

| Rule | Why it exists |
|---|---|
| Only a person publishes or sends | An agent once published a draft without asking |
| Facts come from a person or a source | An agent invented customer reviews for a landing page |
| Check the result, not the report | Two of ten agents in a batch reported "done" and weren't |
| Test on a real phone before it ships | An e-mail passed every test and was unreadable in Gmail dark mode on an iPhone |

Each rule is a short file the agents read before every task. When a rule keeps
getting broken anyway, it becomes a hook that blocks the action.

<img src="brand/divider-2.png" alt="" width="100%">

<img src="brand/footer.png" alt="Tereza Kohutová, Prague. 13 repos, each with tests." width="100%">
