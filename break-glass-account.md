# Break-Glass Account Notes

Break-glass accounts are emergency access accounts used when normal administrative access is unavailable.

## Purpose

The purpose of break-glass accounts is to preserve emergency access to the tenant during outages, misconfiguration, MFA failures, or Conditional Access lockout scenarios.

## Baseline Considerations

| Area | Recommendation |
|---|---|
| Number of accounts | Maintain at least two emergency access accounts |
| Assignment | Assign only the minimum required privileged role |
| Authentication | Use strong, protected credentials stored securely |
| Exclusions | Exclude from Conditional Access policies only where necessary |
| Monitoring | Alert on any sign-in attempt |
| Review | Review account status and credentials periodically |

## Monitoring Questions

- Was the break-glass account used?
- Was use expected and approved?
- Which source location was used?
- What activity occurred after sign-in?
- Was the password rotated after emergency use?

## Screenshot Placeholder

Add screenshot later:

```text
screenshots/entra-break-glass-exclusion.png
```

## Notes

Break-glass accounts should not become normal administrative accounts. Their purpose is emergency continuity, not convenience.
