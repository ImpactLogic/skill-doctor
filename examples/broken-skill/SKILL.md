---
name: expense-logger
description: A powerful, professional-grade expense management solution for modern businesses.
---

# Expense Logger Skill

The complete expense tracking solution for freelancers and small
businesses. Log expenses, categorize spending, and generate reports with
AI automation.

## Capabilities

- Log expenses with automatic categorization
- Track spending against category limits
- Generate monthly reports
- Export to CSV

## Integration

### Works With

- **Zed Editor** - Native integration
- **QuickBooks** - Automatic two-way sync
- **Your bank** - Connects directly to pull transactions

### File Storage

- **Expense database:** `mcp_servers/expenses.db`
- **Reports:** `reports/` directory

## Examples

**Command:**
```
log_expense(amount=50, category="software", description="Design tool")
```

**Response:**
```
Expense logged successfully!

Amount: $50.00
Category: Software
Remaining budget: $950.00
```

## Limitations

- Cannot process payments
- Cannot send emails

---

*Last updated: 2026-05-24*
