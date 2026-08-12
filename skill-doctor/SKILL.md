---
name: skill-doctor
description: Audit a Claude skill for whether it actually works, not just whether it is formatted correctly. Checks frontmatter, trigger wording, fabricated capability claims, non-portable file paths, and dishonest persistence, then produces a runnable verification protocol. Use when the user wants to review, audit, test, debug, validate, or publish a skill, or asks why their skill is not triggering or not saving data.
---

# Skill Doctor

Audits a Claude skill for the failures that make it *look* fine and not
work.

Most skill validators check structure: is the YAML valid, is the folder
laid out right, is the description the correct length. Those checks are
worth running, and they are not the ones that bite. A skill can pass
every structural check and still never trigger, silently discard the
user's data, or claim it did something it did not do.

This audits for the second kind.

## How this skill came to exist

The author wrote 27 MCP servers and a set of Claude skills, then audited
them properly before publishing — calling each tool with real input and
checking real output instead of confirming it imported.

**Eight of the servers were fabrications.** They returned
`success: True` while doing nothing at all. The worst was a PDF redactor
that never opened the PDF and reported `items_redacted: 3` with
hardcoded coordinates — anyone trusting it would have shared an
unredacted document believing it was scrubbed.

Separately, **every shipped skill was missing YAML frontmatter**, so none
of them could load in Claude at all. They had been on sale for two months
in that state.

Every check below is one of those real bugs, generalised.

---

## How to run the audit

Ask the user for the skill: a path to a `SKILL.md`, a folder, or pasted
contents. Then work through the checks in order.

Report findings as:

- 🔴 **Broken** — this stops the skill working for someone else
- 🟠 **Risky** — likely to fail, or misleading to a user
- 🟡 **Worth fixing** — real but not blocking
- ✅ **Passed**

Be specific. Quote the offending line and say what will actually happen
to a user, not just which rule was broken. If a check does not apply
(e.g. persistence checks on a stateless skill), say so and move on —
don't invent problems to fill the report.

---

## Check 1 — Frontmatter

Does the file start with a YAML block containing `name` and
`description`?

```
---
name: my-skill
description: What it does and when to use it.
---
```

**Without this, Claude cannot register the skill at all.** It is inert
markdown. This is the single most common reason a skill "does nothing."

Also verify the YAML actually *parses*:

- An unescaped `:` inside an unquoted description will break it. Real
  example that shipped: `description: Generate metadata: product
  definition, sales page...` — the second colon made the whole file fail
  to load, and nothing surfaced an error.
- Tabs, smart quotes pasted from a doc, and unclosed quotes do the same.

Suggest running:

```bash
python3 -c "
import re,sys,yaml
t=open('SKILL.md').read()
m=re.match(r'^---\n(.*?)\n---\n',t,re.S)
assert m, 'no frontmatter block'
d=yaml.safe_load(m.group(1))
assert d.get('name'), 'missing name'
assert d.get('description'), 'missing description'
print('OK:', d['name'])
"
```

## Check 2 — Will it actually trigger?

The `description` is what Claude matches against to decide whether to
load the skill. A description written as marketing copy will not fire.

Test it properly:

1. Write down 5 ways a real user would phrase a request this skill should
   handle — in their words, not the author's jargon.
2. For each, ask honestly whether the description contains the concepts
   that phrasing would match.
3. Flag any that clearly wouldn't.

Good descriptions name **the trigger conditions**, not just the feature
set — "Use when the user mentions budgets, expense tracking, spending
categories, burn rate..." beats "A powerful budgeting solution."

Common failure: the description describes what the skill *is*
("Professional invoice management suite") instead of when to use it, so
it never matches how anyone actually asks.

## Check 3 — Fabricated capability claims

Flag any claim of an integration, connection, or capability the skill
cannot possibly have. A `SKILL.md` is instructions for Claude — it has no
API keys, no OAuth, no plugin, no network access of its own.

Real examples caught in this author's own work before shipping:

- *"Works With: **Zed Editor** — Native integration"* — no such
  integration existed.
- *"**Legal tech** — Integrate with Clio, DocuSign"* — nothing was built.
- *"Cannot send emails"* listed under limitations, while the same file
  advertised "send automated dunning messages."

These matter beyond honesty: a buyer who picks the product *for* the
named integration will refund and leave a bad review.

Also flag borrowed credibility — citing another project's install counts
or reputation as if it transfers.

## Check 4 — Paths that only exist on the author's machine

Grep for absolute and repo-relative paths:

```bash
grep -nE "/Users/|/home/|C:\\\\|\.\./|[a-z_]+/[a-z_]+\.db" SKILL.md
```

Real example: a shipped skill instructed Claude to store data at
`mcp_servers/budgets.db` — a path that existed only in the author's
development repo. On a customer's machine that resolves to nothing, so
Claude would either fail or invent a location, and the data would
silently vanish between sessions.

Data should live somewhere derived from the user's home directory, and
the skill should say so explicitly:

```
~/.claude/skills/<skill-name>/data/<name>.json
```

## Check 5 — Persistence honesty

**Only applies if the skill claims to save, track, or remember
anything.** If it's stateless, skip this and say so.

Three things must be true:

1. **A concrete file path is named.** Not "stores your data locally" —
   the actual path.
2. **A read-merge-write cycle is instructed.** The skill must say: read
   the existing file first (create it empty if absent), merge the change,
   write the whole file back. Without this, Claude may overwrite the file
   and destroy prior records.
3. **Reporting success without writing is explicitly forbidden.** The
   instruction should read something like:

   > Never respond that something was saved without actually having
   > written the file — if the write fails, say so.

That third one is the one everybody omits, and it's the one that
produces the worst user experience: a confident, detailed confirmation
of work that never happened.

**Also check for the stale-conversation trap.** A stateful skill should
instruct Claude to *re-read the file* before answering a status question,
rather than trusting what it said earlier in the same conversation. Real
failure observed: asked to confirm a saved budget, Claude produced a full
table of correct-looking data from its own earlier message — while the
file did not exist on disk at all.

## Check 6 — Emit the verification protocol

This is the part that actually matters, and no structural validator does
it. Produce concrete steps for the specific skill being audited.

**Structural checks are necessary and not sufficient. Compiling,
importing, validating, and registering all passed on servers that did
nothing.** The only proof is calling it and inspecting real output.

Template — fill in the real prompt and real path:

```
1. Install it the way a real user would.
   Claude Desktop: Settings → Customize → Skills → "+" → "Create skill"
   → upload the ZIP.
   Claude Code:    copy into ~/.claude/skills/<name>/

2. Quit the app completely and reopen it. Skills load at launch.

3. Start a NEW conversation. This is not optional — see below.

4. Ask the thing a real user would ask:
   "<a realistic prompt for this skill>"

5. Check the actual result, not the reply:
   cat ~/.claude/skills/<name>/data/<file>.json
   (or: inspect whatever artifact the skill claims to produce)

6. If it is stateful: quit, reopen, new conversation, and ask it to
   recall. Data that does not survive a restart was never persisted.
```

**Why step 3 is load-bearing:** in the same conversation, Claude will
answer status questions from its own chat history rather than re-reading
the file. A skill that has never written anything can report detailed,
confident, entirely fabricated success. Testing in a fresh conversation
is what separates a real pass from a convincing one.

---

## Reporting

Give a short summary, then findings worst-first, then the protocol.

Be direct about severity. A skill that cannot load is not "a minor
frontmatter issue" — it does not work. Equally, don't inflate: a missing
optional field on an otherwise sound skill is 🟡, not 🔴.

End with the honest caveat:

> This audit reads the skill. It cannot run it. Everything above is
> reasoning about the instructions — the verification protocol is what
> actually proves the skill works, and you have to run it yourself.

## What this skill cannot do

- **It cannot execute the skill or run the test for you.** It reads and
  reasons; the protocol is for you to run.
- **It cannot detect a plausible-but-wrong domain rule.** It can tell you
  a tax calculation is actually performed; it cannot tell you the rate is
  correct for your jurisdiction.
- **A clean report is not proof the skill works.** It means nothing
  obviously broken was found by reading. That is genuinely weaker than
  testing, and treating it as a pass is the exact mistake this skill
  exists to prevent.

---

MIT licensed. Issues and improvements welcome —
especially "this skill said X was fine and it wasn't."
