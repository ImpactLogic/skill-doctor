# skill-doctor

A Claude skill that audits *other* Claude skills for whether they
actually work — not just whether they're formatted correctly.

**Free. MIT. One file.**

---

## Why this exists

I wrote 27 MCP servers and a set of Claude skills. Before publishing, I
sat down to audit them properly — calling each tool with real input and
checking the real output, instead of confirming they imported.

**Eight of the servers were fabrications.** Not buggy: fake. They
returned `success: True` while doing nothing at all.

The worst was a PDF redactor. It never opened the PDF. It returned
`{"success": true, "items_redacted": 3}` with hardcoded coordinates.
Anyone trusting it would have shared an unredacted document believing it
was scrubbed.

Separately, **every one of my shipped skills was missing YAML
frontmatter**, so none of them could load in Claude at all. They'd been
on sale for two months in that state. One was broken by nothing more
than an unquoted colon in the description.

None of that was caught by structural validation. All of it passed
compiling, importing, and registering.

## The gap this fills

Existing skill validators check structure — YAML validity, folder
layout, naming, content density. Those are worth running.

They also, by their own description, *"won't tell you if your skill
actually works, just whether it's properly structured and
machine-readable."*

That second thing is what breaks in production. This audits for it.

## What it checks

| # | Check | The real bug behind it |
|---|---|---|
| 1 | **Frontmatter loads** | Missing/invalid YAML = skill is inert markdown. An unquoted `:` silently killed one of mine |
| 2 | **Will it trigger?** | Descriptions written as marketing copy never match how users actually ask |
| 3 | **Fabricated capabilities** | "Native Zed integration", "syncs with QuickBooks" — a `SKILL.md` has no API keys, OAuth, or network |
| 4 | **Portable paths** | A skill pointing at `mcp_servers/data.db` loses every customer's data |
| 5 | **Persistence honesty** | Does it instruct read-merge-write? Does it forbid claiming success without writing? |
| 6 | **Surface verification** | A skill can assume filesystem/network access it doesn't have on the surface it's actually sold for |
| 7 | **Writer-tracing** | A data file existing is not proof the skill wrote it — I nearly deleted real code over this exact mistake |
| 8 | **Trigger collision** | Two skills that can both plausibly match the same request will silently write to the wrong one |
| 9 | **Verification protocol** | Emits the actual steps to prove it works — the part no linter does |

Checks 6–8 were added 2026-08-12, after running this audit on an
unrelated set of products and then testing them by hand anyway — the
audit passed cleanly; manual testing found three more bugs it hadn't
been taught to look for yet. Details in `skill-doctor/SKILL.md`.

## Install

**Claude Desktop:** Settings → Customize → Skills → "+" → "Create skill"
→ upload a ZIP of the `skill-doctor/` folder.

**Claude Code:**
```bash
mkdir -p ~/.claude/skills/skill-doctor
cp skill-doctor/SKILL.md ~/.claude/skills/skill-doctor/
```

Then: *"Audit this skill for me: ~/.claude/skills/my-thing/SKILL.md"*

## Try it on something known-broken first

`examples/broken-skill/` is a deliberately broken skill with four real
defects. `examples/README.md` is the answer key.

Run the audit against it before trusting it on your own work — which is
the whole argument of this skill, applied to itself.

## The one thing worth taking away

**Compiling is not working. Registering is not working.**

Every fake server I shipped passed those checks. The only thing that
caught them was calling the tool and looking at the output — and, for
anything stateful, writing then reading back in a **fresh conversation**.

That last detail matters more than it sounds. In an existing
conversation, Claude will answer "is my data saved?" from its own chat
history rather than re-reading the file. I watched it produce a
complete, confident, correctly-formatted table of budget data — while
the file did not exist on disk at all. A fresh conversation is what
separates a real pass from a convincing one.

## What it can't do

- **It can't run the test for you.** It reads and reasons; you run the
  protocol.
- **It can't catch a plausible-but-wrong domain rule.** It can tell you a
  tax calculation actually happens; not whether the rate is right.
- **A clean report is not proof.** It means nothing obviously broken was
  found *by reading*. That's genuinely weaker than testing, and treating
  it as a pass is the exact mistake this exists to prevent.

## Related paid work

skill-doctor is free and stays free. It exists because I audited my own
Claude skills and found I'd been shipping broken ones.

Some of what came out of that, I sell — including
[Security Scanner](https://impactlogic.gumroad.com/l/security-scanner?utm_source=github&utm_medium=readme&utm_campaign=skill-doctor-launch),
a skill that scans source files for hardcoded secrets, injection
patterns, and unsafe shell calls. Pointing it at my own MCP server code
turned up a real `eval()` arbitrary-code-execution bug in a document
manager I'd written, which is the only endorsement I can honestly give
it.

Nothing here is a trial or a teaser for that. If skill-doctor is all you
want, take it and go.

## Contributing

Bug reports welcome, especially **"skill-doctor said X was fine and it
wasn't."** That's the failure mode I care about most. If you send a PR,
say how you tested it.

## License

MIT — see [LICENSE](LICENSE).
