# Baseline Conditional Access Policies

This page records a practical baseline policy catalogue for Microsoft Entra Conditional Access.

## Policy Catalogue

| Policy | Users | Cloud Apps | Conditions | Grant / Session Control | Notes |
|---|---|---|---|---|---|
| Require MFA for administrators | Admin roles | All cloud apps | Any location | Require MFA | Exclude break-glass accounts only |
| Block legacy authentication | All users | All cloud apps | Client apps: legacy authentication | Block access | Test carefully before enforcement |
| Require MFA for external access | Guests / external users | Selected apps | Any location | Require MFA | Useful for B2B collaboration |
| Require compliant device for sensitive apps | Staff users | SharePoint / Teams / Exchange | Device platform as required | Require compliant device | Align with endpoint management capability |
| Require MFA for risky sign-ins | All users | All cloud apps | Sign-in risk medium or high | Require MFA or password change | Requires appropriate licensing |
| Session control for browser access | Selected users | Sensitive apps | Browser access | App enforced restrictions or sign-in frequency | Balance security and user experience |

## Design Principles

- Start with report-only mode before enforcement.
- Exclude emergency access accounts with strict governance.
- Avoid broad exclusions for convenience.
- Document business justification for each policy.
- Test using pilot users and known scenarios.
- Review sign-in logs after rollout.

## Evidence to Capture

- Policy list overview
- Individual policy settings
- Exclusion settings
- Report-only results
- Sign-in log Conditional Access outcome
