## v0.5.7 (2026-12-03): the verification ledger records the X-link release

- **The ledger's newest section is the shipped version again.** 0.5.6 changed README's link to @sshlg93 and
  added no section to `docs/evidence/verification.md`, so the ledger still described an older version; the hub's
  validator counts that as a lagging ledger. This release adds the section. Nothing else changes.

## v0.5.6 (2026-12-02): the X link opens the profile, not the follow dialog

- **README's link to @sshlg93 is the profile itself.** It pointed at `x.com/intent/follow`, which
  opens X's follow dialog instead of the profile; it now points at https://x.com/sshlg93, with the
  visible text unchanged. Owner order of 2026-12-02, relayed by the Fabric CEO. Nothing else changes.

## v0.5.5 (2026-11-11): Bot API 10.4, Telethon 1.45.0, neutral survey wording

- `telegram-bots` is pinned to Bot API 10.4 (released 2026-11-09, the latest on
  `core.telegram.org/bots/api-changelog` when checked on 2026-11-11), with a one-line note of
  what is new and relevant: HTML widgets (`sendWidget`, `answerWidgetQuery`) and the update
  types `widget_query` and `shared_widget_query`. The "still the latest" phrasing is gone. The
  default `allowed_updates` exclusions (`chat_member`, `message_reaction`,
  `message_reaction_count`) were re-read on the live `setWebhook` and `getUpdates` pages the
  same day and still hold.
- `telegram-miniapps` records the 2026-11-11 re-check: 10.4 changed nothing in Mini Apps.
- `telegram-userbots` records the 2026-11-11 check against Telethon 1.45.0 (layer 229, the
  latest on PyPI). Its changelog entry adds one reconnect fix; every Telethon class and error
  name the skill cites was found in the 1.45.0 wheel, and the client still neither stores nor
  sends `future_auth_token`. No doctrine changed.
- The field surveys are described neutrally ("eight production bots surveyed") instead of naming
  the machine they were measured on, since this repository is public.
- Printed strings and contributor templates carry no em dash: the installer's messages, the two
  fixtures' printed lines, the pull request and bug report templates. The pull request
  template's `npm test` line named test files this repository does not have; it now lists the
  real gate.
- `test/evals/RESULTS.md` and `SKILL-CARD.md` say the last eval run measured 0.1.10 with
  unversioned model names and predates the current version. Not re-run.

## v0.5.4 (2026-10-25): descriptions within a 300-character budget

- Every skill description now fits a budget of about 300 characters (hub board row B-255 (a)):
  Claude Code lists every installed skill's description each session against a shared budget of
  about 30,000 characters, and the operator's listing measured 51,178, so less-used skills lost
  their descriptions. Measured with whitespace collapsed: `telegram-bots` 419 → 291,
  `telegram-miniapps` 461 → 297, `telegram-userbots` 442 → 297; total 1322 → 885.
- Each description keeps its router sentence, its boundary against sibling skills, the opt-out
  phrase and a short English and Russian trigger list. Every quoted trigger the description
  dropped is kept in the body's `## Triggers` section, so the family hook's words stay advertised
  (`test/advertised_check.js` in the hub).

## v0.5.3 (2026-10-24): the ledger change, released

- The same content as 0.5.2, released under an annotated tag. `v0.5.2` was pushed
  as a lightweight tag, which the release workflow refuses before publishing
  anything, and the repository rules keep tags; so `v0.5.2` names no release and
  nothing was ever published as 0.5.2.

## v0.5.2 (2026-10-24): the verification ledger names the shipped version

- `docs/evidence/verification.md` gains a section for the 0.5.1 content: the
  checks that ran, the fixture's self-test, the telegraf release the reference
  was read against, and the published artifact. The umbrella's catalogue check
  refuses a member whose ledger names an older version than it ships, which kept
  0.5.1 from being pinned. No skill text changed.

## v0.5.1 (2026-10-24): a bot under load

- **Why 0.5.1 and not 0.5.0:** a `v0.5.0` tag was pushed by mistake on the
  previous `main` commit, before this change had merged. Its release run was
  cancelled before anything was published (npm stayed at 0.4.0, no GitHub
  release), and the repository rules keep tags, so that tag stays and names no
  release. Nothing was ever published as 0.5.0.

- **`telegram-bots`: new reference `references/high-load.md`.** One slow update
  must not hold every chat. Telegraf 4.16.3 awaits `Promise.all` over the whole
  batch before the next `getUpdates` and races each handler against a 90 s
  `handlerTimeout` (read in its source on 2026-10-23), so one handler waiting on a
  slow Telegram stops the bot for everyone. The page covers a dispatcher behind
  `bot.handleUpdate` (a queue per chat, a ceiling across chats, a per-chat cap,
  payments outside the ceiling), guards that must measure from arrival once work
  is queued, why a screen must not be superseded at queue time, timeouts that
  free the caller rather than the work, a shutdown that stops the poll first and
  refuses to restart it, and the measurements and non-flapping alarms that show
  the problem before a user does.
- **New fixture `fixtures/update_pump.py`.** A discrete-event simulation on a
  virtual clock with nine rules; `--self-test` removes each and watches its
  invariant fail. Run by `npm test`.
- Lessons come from the verification rounds of a production bot's dispatcher
  (2026-10-23/24); no project is named.

## v0.4.0 (2026-10-20): short router descriptions

- Every skill's front-matter `description` is now a router, not a manual: one
  "Use when" sentence, a "Not for" boundary naming the sibling skill, the opt-out
  phrase (no telegram, без телеграма) and 8 English and Russian triggers.
  Lengths before and after: telegram-bots 958 to 419, telegram-userbots 876 to 442,
  telegram-miniapps 837 to 461 (2,671 to 1,322 chars in total).
- Why: Claude Code shares about 30,000 chars of skill listing across every installed
  skill. Measured on 2026-10-20, the operator's listing held 29,995 chars for 134 skills
  and 81 of them showed no description. Plugin skills cannot be hidden, so description
  length is the only lever.
- Every trigger phrase removed from a description moved verbatim into a new
  `## Triggers` section at the end of that skill's body, so the family's routing hook
  still finds each of its words in the skill's text.
- `test/validate.py`: the house description limit drops from 970 to the family cap of
  500 chars (the standard's 1024 stays the hard limit); the padding plant derives its
  length from the cap and still lands between the two.

## v0.3.0 (2026-10-19): sessions, host trust and gift offers, each from a primary source

Every sentence added below was checked on 2026-10-19 against a primary source
fetched that day; the source list and the candidate claims left out (no primary
source) are in [the packet](docs/evidence/feed-1019/README.md). The Bot API pin
stays at 10.3: the changelog still lists it as the latest release.

- **`telegram-userbots`: what logging out ends.** `auth.logOut` may return a
  `future_auth_token` that skips the next login code, so the two-step password
  is the real gate. Sessions are listed with `account.getAuthorizations` and
  terminated with `account.resetAuthorization` / `auth.resetAuthorizations`,
  which refuse from a session under 24 hours old. A new login reaches the other
  sessions as `updateNewAuthorization` and confirms itself after
  `authorization_autoconfirm_period`. `tg://login?token=` logs in whoever
  generated the token; `t.me/login/<code>` carries the code. `+888` numbers get
  their code on Fragment, behind the wallet. Telethon 1.44.0 class names given.
  The checklist gains a sixth item.
- **`telegram-miniapps`: the host and the device.** A threat-model line from
  *Don't Trust the Super-App* (arXiv:2609.11814): a super-app host can capture
  a mini-app's UI, read its storage and inject script, so the client is trusted
  by construction. Secrets go to `SecureStorage` (Keychain or Keystore, 10
  items), not `DeviceStorage` or `localStorage`, with the TENET storage findings
  (arXiv:2608.17538). TON Connect 5.0 is a renumbering of ui 3.1.0, whose typed
  errors and `error.name` change break handlers written for 3.0.x. The
  checklist gains a sixth item.
- **`telegram-bots`: the official Markdown docs and a second channel.**
  `core.telegram.org/bots/api.md` and per-method `.md` files are the official
  machine-readable form (Markdown, not a JSON schema). A practice note on
  keeping a second channel when the audience can lose access to Telegram.
  `payments-stars.md` gains the native gift purchase offer (payment reserved,
  `UniqueGiftInfo.origin = "offer"` since Bot API 9.3) and the accept-is-a-send
  trap it replaces.
- Descriptions, routing triggers, fixtures and the installer are unchanged.

## v0.2.4 — 2026-10-13

- Validate the owner board's table shape, unique task IDs and immediate Markdown
  separator before accepting a change.
- Validate the release job's full-history checkout and refusing ancestry check;
  reject unsupported or ambiguous workflow shapes. Forty-two process controls
  cover hostile edits and valid board/workflow forms.
- Run complete hosted validation nightly at 23:00 Europe/Warsaw or once for an
  explicitly frozen draft-to-ready candidate. Tag releases retain their existing
  validation and publication checks.

## v0.2.3 — a lightweight tag cannot publish a release

- **The release refuses a lightweight tag.** `release.yml` gains one step, right after
  checkout and before any gate: `git cat-file -t` on the tag must print `tag`; a `commit`
  fails the job with the remedy (`git tag -a <tag> -m '<release>'` at the same commit)
  before anything is published. `git describe` and `git submodule status` see annotated
  tags only, and the 2026-10-09 family wave cut four lightweight member tags that the
  umbrella then read as each member's previous release. The step is identical across the
  family (umbrella plan 2026-10-10, T5 / REQ-6). Published tags are not re-cut.
- No skill, reference or installer change.

## v0.2.2 — «добавь Telegram-бота» reaches the bot skill

The 2026-10-08 family routing audit found that a request written with the inflected or
Latin-script name of a bot — «добавь Telegram-бота» — loaded no skill at all. The
`telegram-bots` description carried «телеграм бот» with a space and nothing else, and
a match on words cannot see one form inside another.

- **`telegram-bots` now names «Telegram-бот», «Telegram-бота» and «телеграм-бота» in
  its first sentence,** beside "Telegram bot". They lead rather than join the trigger
  list at the end, because harness listings cut long descriptions and the cut falls
  well before the `Triggers -` clause. The description is 958 characters, inside the
  970 house limit.
- **The trigger corpus gains `q13`** («добавь Telegram-бота в проект», should trigger),
  held out in the validation split. It is data for the next measured run, not a result:
  `test/evals/RESULTS.md` still records no model runs.
- **The house-limit plant now derives its padding.** It appended a fixed run of words,
  which at 905 characters landed between 970 and 1024; at 958 it overshot the 1024 cap,
  and `npm run test:negatives` reported the plant BROKEN because the validator refused
  it for the cap rather than the house limit. The plant now computes the length that
  lands midway between the two limits, so the next description edit cannot silence it.

## v0.2.1 — the README names both ways to reach a skill

Hygiene from the 2026-09-13 family audit (HK-11). The install section showed four
channels and no invocation form, so a reader who installed the pack had nothing telling
them what to type. Both forms are written — `/telegram-dev:<skill>` and `/<skill>` —
because which one resolves depends on how the pack was installed, and promising one is
how a reader concludes the skill is not there.

## v0.2.0 — the userbot reference stops hiding its second half

Sherlock external-v3 (12 findings) plus the House audit gap that surfaced with them.

- `telegram-userbots/references/rate-and-flood.md` passed 100 lines and had no
  `## Contents` list. FloodWait pacing, the sanctioned `takeout` path and the
  errors worth handling by name were all past the fold an agent previews.
- CI now MEASURES the token budget with a real tokenizer instead of estimating it.

## v0.1.11 — a $schema that resolved to nothing, in both manifests

Both manifests declared `https://json.schemastore.org/claude-code-plugin.json`.
SchemaStore **404s** that address, and has for every one of this repository's
eleven releases. Nothing failed, which is the whole problem: a `$schema` naming a
dead address is worse than no `$schema` at all, because an editor or a validator
that follows it gets an error instead of a schema, and the tree reads as
conformant while nothing is checking it. `claude plugin validate --strict` was
green throughout — it does not follow `$schema`.

Measured 2026-08-31, `curl -sSL -o /dev/null -w '%{http_code}'`, following
redirects to `www.schemastore.org`:

| address | code |
|---|---|
| `claude-code-plugin.json` | **404** |
| `claude-code-plugin-manifest.json` | 200 — "Claude Code Plugin Manifest" |
| `claude-code-marketplace.json` | 200 — "Claude Code Plugin Marketplace" |

- **`plugins/telegram-dev/.claude-plugin/plugin.json` now declares
  `claude-code-plugin-manifest.json`** — the live name for what it is.
- **`.claude-plugin/marketplace.json` was wrong three ways at once**, and only
  one of them was the address. Its declaration named the dead schema; it named
  the **plugin** document type for a **marketplace** document, which are
  genuinely different shapes (a marketplace entry requires `source`, a plugin
  manifest has no such key); and it sat **inside the plugin entry**, where
  `$schema` is inert — only the root declaration is ever read. So the document
  had no effective `$schema` at all. It now carries the marketplace schema at
  the root and nothing nested, matching the shape five other family members
  already ship.
- **The swap is not the receipt.** Both documents were validated with
  `jsonschema` against the schemas fetched from their declared addresses, and
  both pass: titles "Claude Code Plugin Marketplace" and "Claude Code Plugin
  Manifest". `claude plugin validate . --strict` and
  `claude plugin validate plugins/telegram-dev --strict` both green.

### The guard, in two halves that do different jobs

`npm test` is stdlib-only and offline **by design** — a validator that needs the
network is one that stops running on a train. So it cannot resolve an address,
and a guard that pretends otherwise would be the same class of lie as the dead
`$schema`. The two halves are split accordingly, and they share one address map
so there is no copy to drift:

- **Offline, in `test/validate.py` (check 14).** An allowlist, not a blocklist of
  the one dead name — the next wrong address will not be this one, and exactly
  two are right here. It refuses a dead address by name, a schema naming the
  wrong document type, a `$schema` in the inert nested position, and a manifest
  declaring none at all.
- **Networked, in `test/check_schemas.py`.** Resolves every declared `$schema`
  and validates each document against what that address actually serves. Kept
  out of `npm test`, wired into `validate.yml` as its own step. It exits **2**,
  not 0, when SchemaStore is unreachable, and that step warns rather than failing
  — a gate that goes red on somebody else's outage is one people learn to re-run
  past, and the offline half still holds underneath.

Both halves were watched refusing. The offline one was run against the **released
v0.1.10 tree** with only the new validator dropped on top, and it named all three
defects separately (`rc=1`); the networked one was run against a planted dead
address and reported `HTTP 404 (final https://www.schemastore.org/claude-code-plugin.json)`.
Self-test 11 → 15 plants, one per branch of the new check; validator 13 → 14
checks.

**The third member of the family to carry this exact dead address**, and the
reason it is written down here rather than just fixed: `super-ux` and
`agent-stack` chose the resolving names from the start, `sheleg-dev` found and
fixed its own pair in v0.11.2, and this repository was carrying it at the same
time. It is a copy-paste lineage, not three coincidences, so the pattern belongs
in a changelog where the fourth repository's author can find it.

- Also corrected: `SKILL-CARD.md` claimed "Evaluation status: authored and
  schema-validated; no model run claimed", which v0.1.10 made false — the evals
  were executed on 2026-08-31 and `test/evals/RESULTS.md` carries two dated rows
  (claude-haiku, claude-sonnet) with their method. The card now says what the
  file says.

## v0.1.10 — the references named, the runtime declared, the evals finally run

Three audit tails (TG-04, TG-05, TG-06), each with the check that keeps it true.

- **The README now names all ten bundled reference files** in a per-skill
  table — what actually arrives in a repository was previously visible only by
  reading three `SKILL.md` files. The table is not trusted: a new validator
  check compares it to the tree **both ways** (a row pointing at nothing and a
  file the table misses both refuse), and the stated count is derived like the
  skill count, never typed. Watched failing against the v0.1.9 tree before the
  table existed: 13 failures — 10 unnamed references, 1 missing count sentence,
  plus the two below.
- **`telegram-bots` and `telegram-miniapps` declare
  `compatibility: Fixtures run with python3 (standard library only)`** — both
  ship runnable python3 fixtures and said so nowhere a host could read it.
  Plain YAML scalar, no colon-space (the defect class the family shipped twice
  this week); all three front matters re-parsed with `yaml.safe_load` as the
  receipt. The validator now refuses a skill that ships `.py` fixtures without
  a python3 `compatibility` line, so the next fixture-carrying skill cannot
  skip it. `telegram-userbots` ships no fixtures and correctly declares
  nothing.
- **The evals were executed for the first time** — `RESULTS.md` had said
  "authored, never executed" since the suite landed. Two dated rows now exist
  (claude-haiku, claude-sonnet): all 12 trigger queries asked 3× each per model
  in fresh sub-agent sessions per the eval protocol, all 3 scenarios run per
  model and scored line by line, with the method and its limits stated in the
  file. Headline: positives 36/36 per model, always on the intended surface;
  the near-miss negatives are where the models differ (haiku 17/18, sonnet
  12/18 — q07/q08/q10/q12 pulled toward the pack under sonnet). Scenario
  lines: sonnet 12/12 with the skills loaded, haiku 6/12 answering from
  memory — reproducing the exact defects the fixtures plant. Recorded
  instead of guessed.
- Self-test grew 9 → 11 plants (the README reference table and the missing
  compatibility declaration), validator 12 → 13 checks.

## v0.1.9 — the installer refuses the shadow it shipped

This repository is the live incident site the whole family's fix is named
after: **on 2026-08-29 a bare `npx @ssheleg/telegram-dev` created three plugin
shadows on the operator's machine** — all three skills landed as plain copies
in `~/.claude/skills/` while the `telegram-dev` plugin was enabled, and a plain
copy outranks the plugin and serves the version it was copied from forever.
Nothing here looked before writing, and CI tested a fresh `HOME` only, so the
plugin-present case had never run anywhere.

- **Both installers now refuse that write** (canon: `make-skill` v0.25.0,
  `distribution.md` §3). Before touching `~/.claude/skills/`, the target home's
  `~/.claude/plugins/installed_plugins.json` is read — plugin keys are
  `<name>@<marketplace>` and the two names differ often — with the
  `plugins/marketplaces/telegram-dev` directory kept only as the fallback
  signal, because it under-reports: a directory-sourced marketplace has no dir
  there at all. The refusal exits **3**, prints the remedy with the spec taken
  from the JSON (`claude plugin marketplace update telegram-dev`, then
  `claude plugin update <spec>`, or the family launcher
  `npx --yes sshlg-skills@latest update`), and offers an explicit `--force`
  override. A missing or corrupt JSON reads as "no plugin" — fail open, never
  crash: the fresh HOME is the common case. Only the Claude Code channel is
  gated; installs into other agents are untouched.
- **`test/installer_test.js`** runs both installers as processes against
  throwaway HOMEs: plugin-present refuses with the remedy and writes nothing
  (all three asserted), a differently-named marketplace spec reaches the remedy
  verbatim, `--force` installs, corrupt JSON installs, a prefix-collider
  (`telegram-dev-extra@x`) does not false-refuse, the marketplaces-dir-only
  signal still refuses, and a fresh HOME still installs — 11 cases, mirrored
  for `install.sh`. Watched failing against the pre-fix installers before the
  fix landed: 7 cases red, the plugin-present one reproducing the incident
  exactly (exit 0, three shadows written). Wired into `npm test` and CI.
- **Both success paths now end by saying how the next version arrives** —
  "Installed" is not a complete sentence, and an install nobody knows how to
  update is the frozen copy waiting to happen.
- **The dead "manual gate" blocks are gone from both installers.** Each carried
  an existence-guarded notice copied from `sheleg-dev` that pointed at
  `plugins/telegram-dev/hooks/hooks.json` — a file this plugin has never
  shipped — cited a README section ("The manual gate") that does not exist
  here, and claimed "since v0.7.0" in a 0.1.x repository. The guard never
  fired, so the lie was silent; the blocks and their comment paragraphs are
  removed.
- **`SKILL-CARD.md` is now the fifth surface the one-version check reads.** The
  card said `0.1.7` while everything else said `0.1.8`, because nothing
  compared it. `check_one_version_five_files()` refuses that drift now, and the
  negative self-test plants it — derived, never typed, like the version plant
  before it.

## v0.1.8 — the channel that sends the installs, on npm too

- The `skills.sh` badge reached GitHub in the previous cycle and stopped
  there: npm serves the README and the metadata from the last **publish**, so the package
  page still showed no badge.
  This release carries it across.
- No behaviour changes. Cut because a change that lands on `main` and never publishes is a
  change the package's own readers cannot see.

## v0.1.7 — the shared seam is explicit

Both shared validators now state `diverges: none`, completing the umbrella
mechanism contract.

## v0.1.6 — shared guards identify their owner

The eval and social-preview validators now declare their umbrella-owned shared
mechanisms, making their family provenance explicit and machine-checkable.

## v0.1.5 — three Telegram surfaces, one public review contract

The pack now carries a root skill card, positive and near-miss routing cases,
three behavioral scenarios and an explicit unexecuted-results ledger. The README
opens with one install and a duplicate-update request, the generated social
preview is committed, and CI runs the pinned house audit plus a planted eval
schema failure. Bot API, MTProto and Mini App behavior are unchanged.

## v0.1.4 — a first publish takes longer to propagate than the check allowed

`@ssheleg/telegram-dev@0.1.3` published correctly — `npm publish` printed
`+ @ssheleg/telegram-dev@0.1.3` and signed provenance into the transparency log —
and the release still went red, on the step that polls the registry for three
minutes. A **first** publish creates the package document, which propagates more
slowly than a new version of one that already exists; the replica served nothing
for over three minutes and then served it.

So the poll runs for ten minutes, and it now tells the two cases apart: *the
registry does not know this package at all* and *it knows the package and not this
version* are different problems, and the first one is worth saying is a
propagation check rather than a publish check — because the publish had already
succeeded when this fired.

Also in this release: the README records that DeepSeek Harness loads this pack
with no plugin to write.

## v0.1.3 — the coordination snapshot exists, and something links it

`agent-sync check` wants two things beyond a parsed config: a setup snapshot, and
an agent instruction file that links it — because an agent that cannot find the
snapshot infers the pipeline instead. The umbrella runs that check across every
repository declaring coordination, and this one was the ninth and the only one
failing it.

`docs/AGENT_SYNC.md` is now generated rather than written, and `CLAUDE.md` links
it beside the four invariants this repository holds and the date every Telegram
fact in the skills was read.

## v0.1.2 — the gate now refuses a dropped routing trigger

The family's routing hook fires on phrases these descriptions have to keep, and a
member releases BEFORE the umbrella re-pins — so a member that drops one ships
green and the umbrella finds out minutes after the tag. This gate now asks the
umbrella's own checker, reading the module the hook itself calls, and discloses
rather than passing when no umbrella sits above the checkout.

Adding it exposed a hole in the umbrella's plant sweep, fixed there: the plant
removed the phrase case-sensitively, and this pack's description says *"auditing a
Telegram bot"* in prose while listing `"telegram bot"` as a trigger. The quoted
one went, the prose one stayed, the guard correctly reported the phrase as still
advertised — and the sweep read that as the guard failing to fire. Nine of nine
members refuse the drop now.

## v0.1.1 — the coordination config ships with the clone, and CI stopped lying about installers

`.claude/agent-sync.json` existed only on the machine that wrote it, which
protects nobody who clones the repository; the umbrella's validator refuses a
member without one, and it was right to.

Two CI steps were adapted from `sheleg-dev` and still asserted that pack's files.
The installer step passed `--no-claude`, a flag belonging to the umbrella
launcher, so the first run exited 2 on a step about installers with nothing wrong
with the installer. The release smoke test looked for
`crypto-payments/references/heleket-provider.md`. Both now derive their list from
this tree and run the shipped `initData` fixture from the installed copy — a
skill whose references did not travel arrives as a body full of links to nothing.

And the version plant in the validator's own self-test named a literal `0.1.0`,
so it stopped planting anything the moment the version moved. It reported itself
`BROKEN` rather than passing, which is the behaviour that found it; it now
derives the number it bumps.

## v0.1.0 — three surfaces, and the line between them

Telegram is three different products behind one brand, and the most expensive
mistakes come from treating them as one. This pack draws the line and puts the
seams on the correct side of it.

**`telegram-bots` — the official HTTP Bot API.** `update_id` is the only
idempotency key an update carries, and a webhook retry, a poller redelivery or a
crash between "work done" and "offset confirmed" all produce the same event
twice. Measured across eight live Telegram bots on this machine on 2026-08-25:
**zero of eight deduplicate on it.** Also here: the `allowed_updates` default
that subscribes you to everything **except** `chat_member`, `message_reaction`
and `message_reaction_count` while returning `ok: true`; the
`X-Telegram-Bot-Api-Secret-Token` header that is the actual check on a webhook;
rate limits as a design constraint (1/sec per chat, 20/min per group, ~30/sec
bulk, and paid broadcasts to 1000/sec); and Telegram Stars, where
`answerPreCheckoutQuery` has **ten seconds** and the grant belongs to
`successful_payment`.

**`telegram-userbots` — MTProto and Telethon.** A bot token is issued to
software; a session is a logged-in human being. The file grants full access with
no password and no 2FA prompt, `FloodWaitError` is the API telling you exactly
how long to wait rather than a failure to swallow, and an account can be limited
or banned in a way a token cannot. The first section is the decision of whether a
user account is needed at all — a 21 MB file is a local Bot API server, not a
permanent liability. Measured here: **three of six** Telethon projects handle
`FloodWaitError`; five of five gitignore the session and none has one tracked,
which is the one trap this estate had already closed.

**`telegram-miniapps` — the web layer.** The entire security model is one signed
query string. `initDataUnsafe` is named that because it is parsed on the user's
device; anything decided from it must be decided again on the server from the raw
`initData`. The verification algorithm ships as a **runnable fixture** rather than
a paragraph — nine checks that watch it refuse a tampered user id, a stale
`auth_date`, a re-serialised `user` field and a key derivation applied backwards.
Also recorded: the SDK package name moved to `@telegram-apps/sdk` (3.11.8) while
the `Telegram-Mini-Apps` organisation still fronts `tma.js` (3.3.0), eight minors
behind, and four of its templates are archived and unsupported.

**Two fixtures, both with their mutants.** `update_delivery.py` holds four
invariants — a redelivered update worked once, a crash mid-work that redelivers
rather than loses, a 429 retried for exactly `retry_after`, and one payment
granted once from any entry point — and `--self-test` removes one rule at a time
and requires each to go red. The first draft of the crash invariant **survived
its own mutant**, because the scenario interrupted after the update rather than
during it; it measures the ordering now.

Read against Bot API **10.3** (released 2026-08-24), Telethon **1.44.0**, and
`core.telegram.org` on 2026-08-25.
