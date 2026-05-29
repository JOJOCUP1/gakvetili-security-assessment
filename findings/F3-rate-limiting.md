# F3 – Missing Rate Limiting

**Severity:** Medium  
**Type:** Security Misconfiguration  
**OWASP:** A05:2021 – Security Misconfiguration

## Description

Public API endpoints do not enforce rate limiting. During testing, 10,000 consecutive requests were sent without receiving a 429 (Too Many Requests) response.

## Impact

- Automated scraping of teacher data at scale
- Brute force attempts on authentication endpoints
- Platform enumeration without restriction

## Recommendation

Enable Cloudflare rate limiting (already configured as CDN):
- Public endpoints: 60 requests/minute per IP
- Auth endpoints: 10 requests/minute per IP
