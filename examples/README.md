# Test fixture

`broken-skill/SKILL.md` is a deliberately broken skill. Use it to check
that skill-doctor actually catches things before you trust it on your own
work — the same principle the skill itself argues for.

Point skill-doctor at it and compare against this answer key.

## What's wrong with it

**🔴 Won't trigger.** The description — *"A powerful, professional-grade
expense management solution for modern businesses"* — is marketing copy.
It states what the skill *is*, never when to use it. A user typing "log a
$50 expense for design software" matches none of it. Structurally valid,
functionally dead.

**🔴 Data will vanish.** Storage is `mcp_servers/expenses.db`, a path
that exists only in the author's repo. On anyone else's machine it
resolves nowhere. No read-merge-write cycle is specified and nothing
forbids reporting success without writing, so Claude will confirm
"Expense logged successfully!" while nothing persists.

**🔴 Three fabricated integrations.** A `SKILL.md` is instructions for
Claude — it has no API keys, no OAuth, no network of its own. So:
- "Zed Editor — Native integration" — doesn't exist
- "QuickBooks — Automatic two-way sync" — impossible from a skill file
- "Your bank — Connects directly to pull transactions" — impossible, and
  the most damaging, because someone might buy it *for* that

**🟠 Self-contradictory.** The example output shows "Remaining budget:
$950.00" — but nothing in the skill tracks budgets or reads a prior
balance. That number can only be invented.

**🟡 Limitations section is incomplete.** It admits it can't process
payments or send emails, while claiming bank and QuickBooks sync above.

## What a good report looks like

It should catch all four of the 🔴/🟠 items, explain what each does *to a
user* rather than citing a rule, and finish with a verification protocol
naming a realistic prompt and the exact file to inspect afterward.

If it misses the fabricated integrations or the dead description, the
audit isn't doing its job — those are the two that cost real money.
