# F5 – DMARC Misconfiguration

**Severity:** Low  
**Type:** Email Security Misconfiguration

## Description

The DMARC policy is set to `p=none`, which means emails that fail DMARC checks are still delivered. SPF uses `~all` (softfail) instead of `-all` (hardfail).

## Current DNS Records

```
_dmarc.gakvetili.ge: "v=DMARC1; p=none;"
SPF: "v=spf1 include:_spf.google.com include:amazonses.com ~all"
```

## Impact

An attacker can craft emails appearing to come from gakvetili.ge addresses and send them to platform users. This enables phishing attacks targeting teachers and students.

## Recommendation

Update DNS:
```
_dmarc.gakvetili.ge  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc@gakvetili.ge"
SPF: change ~all to -all
```
