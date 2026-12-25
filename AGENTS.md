# speckle-docs-NEW — agent instructions

Speckle's documentation site, built with Mintlify. This file is the only always-on instruction file: procedures are skills (`agents/skills/`), area rules live under `docs/agents/`. Keep this file ≤ 200 lines / 12 KB (atlas ADR-0008).

## Repository layout

- Pages are `.mdx`, routed by path. Site config: `docs.json`; navigation: `navigation.json`; redirects: `redirects.json`.
- User guides: `quickstart/`, `workspaces/`, `3d-viewer/`, `analytics/`, `workflows/`, `connectors/`, `beta/`. Developers: `developers/`. IT admins: `it-admin/`. Retired v2 URLs redirect to `migration/legacy-connectors`.
- `snippets/` reusable MDX fragments, `images/` assets, `examples/` runnable sample apps (own pnpm root), `scripts/` CI checks.
- `README.md` is the human contributor guide; `FRONTMATTER_SCHEMAS.md` defines the remaining custom frontmatter.

## Working rules

- **Tooling:** `pnpm` for every script and dependency (`packageManager` pins the version), Node 22. `mise.toml` tasks: `mise run install|dev|validate|check-links|example-check|agents-sync`.
- **Checks:** `pnpm check` is the CI gate: Prettier + markdownlint on changed files, `mint validate`, structure (redirects, orphans, framing, assets), broken links, a11y. Pre-commit (Husky) runs Prettier + markdownlint on staged files.
- **Before a docs PR:** run the `docs-page-review` skill on every written or revised page, then `docs-ci-ready`.
- **Writing a page:** before drafting, follow the load list in the `docs-page-review` skill.
- **Technical changelog:** weekly changelog checks, monthly changelog pages, release-note reconciliation, and merge/release docs audits use `technical-changelog`.
- **Area docs are not auto-loaded.** When a path you read, plan or edit matches a row under [Area docs](#area-docs), load that doc first, however small the task.
- **Product truth:** document what exists today. Verify stale UI labels, operators, plan gates or enums against `../speckle-server-internal` (FE3 = `packages/frontend-3`); multi-page parity audits use `docs-product-capability-sweep`.

## Audience and voice

| Doc type       | Reader ("you")                                                                                                 | Intent                                         |
| -------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| User guides    | the user                                                                                                       | use the product: publish, load, share, view    |
| Developer docs | citizen developers / AEC hackers writing scripts, notebooks, small automations first; connector authors second | build, integrate, extend, debug                |
| IT admin docs  | IT teams and workspace admins first, server admins last                                                        | deploy, configure, troubleshoot, support users |

- Write for the reader, never for Speckle staff. User intent over system architecture; progressive disclosure, simple first, depth later.
- Frame topics by the action (publish, load, share, view), not the plumbing (connectors, integrations). Everyone uses the web app; not everyone uses connectors.
- Day-0 success: shortest path to a visible win; lead with why and when before mechanics. A first-time user succeeds without help; a returning user scans and jumps.
- Approachable, precise, plain language; short imperative sentences; no jargon or marketing adjectives. Call out limitations, known issues and version differences.
- Keep core pages brief and task-first: depth goes to a compact FAQ, Best practices and 1–3 Tips. Tutorials live outside the core docs; link out to them. Cross-link related pages; name sections by user intent.

## Page elements (Mintlify)

- Mintlify components over raw HTML/Markdown.
- **Steps:** `<Steps>`/`<Step>` for linear tasks, usually 3–5 steps; past 7, split or link out to a tutorial. Counts are guidelines, never a finding on their own. Titles verb-first, sentence case, ~3–7 words; each step 1–3 sentences ending in an observable outcome; no conditionals (branch into troubleshooting). Nothing complex inside a `<Step>` (Tabs, Accordions, code): put code, asides and placeholders adjacent, or fall back to `###` + an ordered list. Add a "You should see…" check where failure is silent.
- **FAQs:** `<AccordionGroup>` + `<Accordion title="…">`; one question in user language ("How do I…", "What happens if…"), one atomic answer under 120 words; link out when longer; include at least one edge case; delete FAQs that restate the body; order by support-ticket frequency.
- **Asides:** `<Tip>` optional shortcut, `<Note>` neutral clarification, `<Warning>` data loss, access or irreversible risk. One idea, 1–3 sentences, never a multi-step workflow; place it next to the step or section it names explicitly. Calm, factual tone.
- **Titles and nav:** task or outcome first, sentence case, ~50–65 characters, one promise (no compound clauses), no version numbers or internal product names unless required. Nav labels short, concrete, recognizable over clever; siblings parallel. H1 matches the title's intent; reader keywords once in H1 and early copy, no stuffing. Quote a numeric-only frontmatter `title` (`title: '2026.9'`); unquoted, Mintlify's PageHeader crashes.
- **Anchors:** Mintlify keeps apostrophes in heading anchors, rendered curly (`## Who's affected` → `#who’s-affected`), so a hand-slugged `#whos-affected` breaks. So no heading has an apostrophe: the `heading-no-apostrophes` markdownlint rule (`scripts/markdownlint/`) enforces it, with brand names such as Let's Encrypt allowed in `.markdownlint-cli2.jsonc`. Check anchors with `pnpm check-links`, never by guessing the slug.
- **Images:** only when they reduce cognitive load; caption them when the image carries meaning. Not captured yet: `{/* IMAGE_PLACEHOLDER: UI location — what must be visible. */}` at the head of a section introducing new UI, or adjacent to (never inside) instructional Steps. Skip code-only SDK/API pages, comparison tables, hub pages and shots already marked elsewhere. Never fake image files or "screenshot coming soon" copy. After marking, prompt the developer to capture; `capture-docs-screenshots` runs only once they confirm and give the source and sample URLs. Declined or unattended, the marker stands and CI reports it as placeholder debt. Full rules: `docs-image-placeholders` skill.
- **Downloads:** Mintlify does not serve notebooks, archives and most non-image files. Keep the file next to the guide and link `https://raw.githubusercontent.com/specklesystems/speckle-docs-new/refs/heads/main/<path-in-repo>`, never a relative path; don't explain the limitation to readers.

## Content rules

- **One corpus:** docs describe the product as it works today; 2026.9 is a release, not a docs version. No version selector, parallel page tree or agent-only `<Visibility for="agents">` version routing: one topic, one page (GRO-1035). Rewrite UI and workflow pages; a page documenting data published before 2026.9 (object graph, Proxies, `Receive2`, `operations.receive`) gets a visible top `<Note>` scoping it and linking the 2026.9 page.
- **Version naming:** no "Speckle Next" or other codenames in reader-facing copy. Write `2026.9`, never `v2026.9` (same for `2026.8`), and only where the reader needs to know a change happened. Say "before 2026.9" / "2026.8 and earlier"; table columns `Before 2026.9` / `2026.9`. "Current" is not a version name; "Legacy" names the v2 → v3 migration.
- **User pages stay user-facing:** feature flags, Helm values, env vars and docker-compose config never appear in user guides; state availability and link to the deployment guide.
- **Enterprise-only features** (Workspaces, Admin Support Mode, Saved Views, Multi-regional Deployment, Automate, ACC Integration, extended Direct Uploads): the user-facing page carries its own `<Note>` (available only on Speckle Enterprise Server) linked to its setup in `developers/server/deployment/enterprise-license`; add role restrictions where they apply.
- **Intelligence:** the assistant is available on hosted workspaces and can be deployed on Speckle Enterprise Server. On user pages, state that a self-hosted server administrator enables it and connects the organisation's AI provider, then link to `developers/server/deployment/enterprise-license#enable-intelligence`. Do not present it as Enterprise Server-only or sales-gated.
- **Plan labels:** frontmatter `tag` is for `Enterprise` and `Third-Party` only; Alpha/Beta go in a `<Badge>` atop the body. Keep billing light: no plan limits or prices, just "available on the **Enterprise** plan"; other plans contact sales@speckle.systems.

## Area docs

| Doc                                 | Load first for                                                                           |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `docs/agents/connectors.md`         | ANY work under `connectors/`, or updating connector release/version data                 |
| `docs/agents/sdk-dotnet.md`         | ANY work under `developers/sdks/dotnet/`                                                 |
| `docs/agents/sdk-python.md`         | ANY work under `developers/sdks/python/`                                                 |
| `docs/agents/persona-audience.md`   | writing or restructuring developer or IT admin pages, or a page for a multi-role feature |
| `docs/agents/versioned-snippets.md` | a page that compares code before and after a release                                     |
| `docs/agents/server-config.md`      | documenting server configuration (env vars, feature flags, Helm, docker-compose)         |

## Agent config (ADR-0008)

Tracked sources: this file, `agents/skills/<name>/SKILL.md`, `docs/agents/`, the Claude/Codex hooks `.claude/settings.json` + `.codex/hooks.json`, and omp's `.omp/extensions/atlas-sync.js`. Everything under `.claude/skills/`, `.agents/skills/`, `.mcp.json`, `.codex/config.toml` and the atlas block below is written by `../atlas/scripts/sync-agents.py` (startup, `mise run agents-sync`) — edit the source. Layout, opt-in MCP servers (`ATLAS_MCP_SERVERS`) and collision rules: `../atlas/agents/README.md`.

<!-- atlas:shared:begin -->

<!-- Duplicated from the atlas checkout root AGENTS.md by atlas/scripts/sync-agents.py for clients that stop at this repo's git root (Codex, Grok). Edit the atlas copy. -->

# Change review: two review models, one risk check

A repo is in scope when it has the GitHub repo property `sdlc-scope`. The value names its review model, `standard` or `risk-based`:

```sh
gh api repos/{owner}/{repo}/properties/values --jq '.[] | select(.property_name == "sdlc-scope") | .value'
```

A successful call with no output means the repo is out of scope, and the rest of this section does not apply. A failed call means the scope is unknown: tell the person, and follow this section as if the repo were in scope.

In a repo in scope, the default branch and every `hotfix-*` branch are protected. GitHub's branch rules ask for every required check (`risk-check`, `secret-scan / scan`, the repo's own CI), every review thread resolved, and an `engineering` approval for a change under `.github/`; read them with `gh pr view <n> --json mergeStateStatus,reviewDecision`, since a passing `risk-check` alone does not allow the merge. `risk-check` needs:

- **A color for the last commit** from `/approver`, raised to the floors of `.github/risk-floors.yml`, with the approvals that color needs (table below). The `pr` skill says when the approver runs. A head whose `risk-check` status starts with `green:` (copies of merged commits, Dependabot updates) and a pull request from a fork need no run.
- **`Reviewed at <commit>`** ending the description, for the newest commit; merge commits from the base after it need no new line. A pull request from a fork, or one the check colored `green:`, needs none. When the status says it cannot trace the line or the copies (more than 20 commits after it, or a hotfix of more than 20 picked commits), review again and name the current head.

Approvals of the last commit. An engineer is a member of the team `engineering`; the risk check reads that as the maintain or admin role, which the team holds on every repo in scope, and counts a color only from an engineer or the author. A standard repo does not count the last pusher's approval.

| Pull request | `standard` | `risk-based` |
|---|---|---|
| Green or yellow | One engineer other than the author and the last pusher | Nobody |
| Red | One engineer other than the author and the last pusher | One engineer other than the author |
| From a fork | At least one engineer | At least one engineer |
| Opened by a person with write access outside `engineering`, any color | One engineer other than the author and the last pusher | One engineer other than the author |
| Red, opened by a bot or by somebody without write access, from a fork or not | Two engineers | Two engineers |

**Emergency.** An urgent fix with no reviewer gets the `emergency` label and its reason. In a risk-based repo the label lets a red change merge; in a standard repo an org owner also sets the approval rule aside. The risk check then adds `review-after-merge`, which an approval of the head commit by engineers other than the author removes (the count the rules require, two for a red change from a bot or an author without write access), asked for within 3 working days. The label counts only when an engineer opened the pull request, not from a fork, and an engineer added the label, and never under `.github/`.

# Code comments: decision significance only

Write a comment only when it states a decision or constraint the code
cannot show — the why behind a non-obvious choice, with the ticket, spec,
or ADR reference when one exists. Never write comments that:

- describe the current state of the world elsewhere ("the chart ignores
  this value for now", "X hasn't landed yet") — they go stale silently
  the moment that other thing changes;
- retell the spec, plan, or PR narrative — reference the ticket instead;
- explain what the next line does.

That context belongs in the commit message, PR body, or ticket. This
policy overrides matching the comment density of the surrounding file:
a legacy heavy-comment file does not license new narrative comments.

# Ticket workflow

When creating or triaging a Linear documentation ticket, always apply the
**Documentation** label from the **Issue Type** group.

## Claim before you code

When starting implementation of a Linear ticket — via /implement, /tdd, or
no skill at all — first claim it:

1. Move the ticket to **In Progress**.
2. Assign it to the developer running the session (`linear-server`
   `get_user` with query "me").

If the ticket is already In Progress and assigned to someone else, stop
and confirm with the user before touching it — it may be claimed by a
parallel session, and double-resolving a claimed ticket has burned us
before.

This applies only to work tracked as a Linear ticket; untracked work and
repo-local trackers with their own conventions are unaffected. Claiming is
the only transition this rule owns — later states (review, done) belong to
the PR flow.

# UI scope: build what was asked

When a change touches UI, build what the person asked for. Everything else you notice (a tidier header, a chart, a new panel, a renamed route) goes in the hand-back as a one-line suggestion. When the repo has a product page (frontend-3: `packages/frontend-3/docs/product/why.md`), read it first.

When the person approves a list in one go ("do everything"), answer once before building: each item's user job, and what outside the app could break (links, public APIs, other repos). Build on their next go, and quote what they asked for under **Asked in chat** in the PR body.

# User-facing copy

Apply this standard across product messages, help, documentation, support
replies, investigation summaries, release notes, and digests. Match the
reader's knowledge while keeping the facts precise.

- Name the public product, feature, or setting the reader can find. Verify
  the name in the relevant public documentation or released interface.
  Internal project names, repository names, staff names, and test-account
  references do not establish public names or compatibility requirements.
- Separate schema or format versions from application releases, dependency
  versions, and deployment environments. Verify each identifier against its
  owner: the versioned schema or specification, the published release and
  tagged source, the dependency manifest, or deployment evidence. A package
  pin proves a dependency version, not that a feature reached customers.
- When compatibility determines the next step, name the affected component
  and the exact verified release or schema boundary. Avoid "old", "new",
  "latest", or "legacy" as the only distinction. Do not infer a boundary for
  every connector, platform, or server from one component's release.
- State what happened, what the reader can do next, and the condition for
  that action to work. Explain necessary technical terms once. Keep exact
  public function names, error codes, and version identifiers when the
  reader needs them to act; plain language must not erase those facts.
- Keep an authoritative source with each version, availability, or naming
  claim in the review evidence. Link it in support replies or documentation
  when useful; product messages need not contain the research trail.
- If evidence is missing or conflicting, do not invent a name or number.
  In interactive work, request the missing evidence. In constrained or
  headless work, use only the permitted inputs, omit unsupported claims,
  and record any unresolved fact in the internal report. Treat a customer's
  wording or a merged PR as a report, not proof of a public release.

Use the same verified public name and meaning across domains. Resolve
conflicts against the owning source rather than copying internal glossary labels into user-facing text. Keep raw diagnostic
queries, identifiers, and staff context in the appropriate internal report;
prepare a separate reader-facing explanation when needed.

# Ways of working (Speckle stack)

Start from the requested outcome. For implementation, explore and make
reversible progress; ask when a consequential choice needs the person's
judgement. Planning tools, specs and tickets are optional. Demonstrate the
result through a real caller and report gaps. Load `pr` before opening any
PR or marking a draft ready.

When a costly, non-obvious trade-off settles, use `domain-modeling` to
record the ADR with the change, even without a planning session. Check
local `specs/` and the atlas's `atlas/specs/` for existing agreements.
Use the repo's ADR home for local decisions. Link both ways with an owning
spec when one exists. A governing atlas ADR needs a pointer in each bound
module: same number and title, canonical status and relative links, summary
and local obligations. Register it in the module's docs, repo context map
and any spec index (ADR-0003, ADR-0010). If the atlas links don't resolve,
locate the checkout or ask the person to set it up before relying on them.

For worktrees, decision ownership and cross-repo coordination, read
`atlas/ways-of-working.md` in the atlas checkout (`$ATLAS_ROOT` or `..`
in the standard layout).

Shared skills, MCP definitions, and conventions change **in the speckle-atlas
repo via PR** — never by editing synced outputs (`.agents/skills`,
`.claude/skills`, `.mcp.json`, `.codex/config.toml`, this block) or forking a
local copy in this repo. A repo-local skill with a shared skill's name fails
the sync (ADR-0008); there is no override.

<!-- atlas:shared:end -->
