# Security Assessment Report – gakvetili.ge

## Overview

This repository documents a black-box security assessment of gakvetili.ge, a Georgian educational platform connecting teachers and students.

The assessment was performed by the platform owner to identify security weaknesses before they could be discovered by external actors.

## Findings Summary

| ID | Title | Severity |
|----|-------|----------|
| F1 | Unauthenticated PII Exposure | High |
| F2 | Email Change Without Verification | High |
| F3 | Missing Rate Limiting | Medium |
| F4 | Clickjacking (Missing Security Headers) | Medium |
| F5 | DMARC Misconfiguration | Low |

## What Was NOT Found

- IDOR (Insecure Direct Object Reference)
- SQL Injection
- CORS Misconfiguration
- JWT Algorithm Manipulation (alg:none)
- Mass Assignment
- Admin Panel Exposure

## Repository Structure

```
gakvetili-security-assessment/
├── methodology.md
├── scope.md
├── tools-used.md
├── risk-matrix.md
├── remediation-summary.md
├── reconnaissance/
├── findings/
├── evidence/
└── report/
```

## Disclaimer

This assessment was conducted by the platform owner. All testing was performed against owned infrastructure. No third-party data was extracted or stored.
