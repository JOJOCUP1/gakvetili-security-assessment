# F4 – Clickjacking (Missing Security Headers)

**Severity:** Medium  
**Type:** Security Misconfiguration  
**OWASP:** A05:2021 – Security Misconfiguration

## Description

The main frontend (gakvetili.ge) does not include X-Frame-Options or Content-Security-Policy headers. The site can be loaded inside an iframe on a third-party page.

## Verification

A test HTML page was created containing an iframe pointing to gakvetili.ge. The site loaded successfully inside the iframe.

## Headers Present on api.gakvetili.ge (Correct)

```
X-Frame-Options: DENY
```

## Headers Missing on gakvetili.ge (Frontend)

```
X-Frame-Options: (not set)
Content-Security-Policy: (not set)
```

## Impact

An attacker can embed the platform inside a malicious page with invisible overlays to trick users into clicking buttons or submitting forms without their knowledge.

## Recommendation

Add to CloudFront response headers policy:

```
X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'none'
```
