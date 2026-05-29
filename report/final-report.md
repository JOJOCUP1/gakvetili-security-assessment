# Security Assessment – Final Report
## gakvetili.ge

**Date:** May 2026  
**Type:** Black-box, External  
**Tester:** Platform Owner

---

## Executive Summary

A security assessment was conducted on gakvetili.ge from an external attacker perspective. Testing covered reconnaissance, unauthenticated API analysis, and authenticated endpoint testing using TEACHER and STUDENT role accounts.

Two high-severity findings were identified, both related to access control failures. Three medium and low severity configuration issues were also found. No injection vulnerabilities, IDOR, or JWT manipulation issues were present.

---

## Findings

### F1 – Unauthenticated PII Exposure
**Severity:** High

The public teacher detail endpoint returns sensitive personal data including home addresses without requiring authentication.

**Fix:** Restrict sensitive fields to authenticated responses only.

---

### F2 – Email Change Without Verification
**Severity:** High

The email change endpoint updates the account email immediately without sending confirmation to the original address, creating an account takeover path.

**Fix:** Require confirmation on old email. Invalidate sessions after change.

---

### F3 – Missing Rate Limiting
**Severity:** Medium

No rate limiting on API endpoints. 10,000 consecutive requests returned HTTP 200 without throttling.

**Fix:** Enable Cloudflare rate limiting rules.

---

### F4 – Clickjacking
**Severity:** Medium

gakvetili.ge frontend loads inside third-party iframes. X-Frame-Options and CSP headers are missing.

**Fix:** Add `X-Frame-Options: DENY` and `Content-Security-Policy: frame-ancestors 'none'` via CloudFront.

---

### F5 – DMARC Misconfiguration
**Severity:** Low

DMARC policy is `p=none` — spoofed emails from gakvetili.ge addresses are not blocked.

**Fix:** Update to `p=reject`. Change SPF from `~all` to `-all`.

---

## Negative Results

The following attack classes were tested and found not present:

- IDOR across teacher, lesson, calendar, and session endpoints
- SQL injection via query parameters
- CORS misconfiguration
- JWT algorithm confusion (alg:none)
- Mass assignment on profile and settings endpoints
- Admin panel external access

---

## Remediation Priority

| Priority | Finding | Action |
|----------|---------|--------|
| Immediate | F1 – PII Exposure | Restrict fields in public API |
| Immediate | F2 – Email Change | Add confirmation step |
| This week | F3 – Rate Limiting | Enable Cloudflare rules |
| This week | F4 – Clickjacking | Add headers in CloudFront |
| This month | F5 – DMARC | Update DNS records |
