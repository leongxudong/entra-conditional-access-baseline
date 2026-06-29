# Microsoft Entra Conditional Access Baseline

A lightweight portfolio project documenting practical Microsoft Entra Conditional Access baseline policies for identity security and Zero Trust-aligned access control.

## Project Purpose

The purpose of this repository is to show how Conditional Access can be translated into clear baseline policies, implementation notes, testing steps, and operational considerations.

## Scope

This project covers:

- Conditional Access baseline policy catalogue
- Break-glass account considerations
- MFA and legacy authentication controls
- Device compliance and session control notes
- Implementation checklist
- Screenshot placeholders for policy evidence

## Repository Structure

```text
entra-conditional-access-baseline/
├── README.md
├── baseline-policies.md
├── implementation-checklist.md
├── break-glass-account.md
└── screenshots/
    └── README.md
```

## Baseline Policy Areas

| Policy Area | Purpose |
|---|---|
| Require MFA for administrators | Protect privileged accounts |
| Block legacy authentication | Reduce basic authentication exposure |
| Require MFA for external access | Improve assurance for external or guest access |
| Require compliant device for sensitive apps | Link access to endpoint posture |
| Protect risky sign-ins | Apply stronger controls to higher-risk sessions |
| Exclude break-glass accounts carefully | Preserve emergency access while reducing bypass risk |

## Portfolio Value

This project demonstrates:

- Identity security thinking
- Microsoft-native security capability
- Zero Trust policy design
- Practical governance and implementation planning
- Awareness of operational exceptions and user impact

## Disclaimer

This repository contains learning notes and generic baseline examples only. It does not contain tenant-specific configurations, employer policy, client information, or production screenshots.
