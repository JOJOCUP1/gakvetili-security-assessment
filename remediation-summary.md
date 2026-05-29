# Remediation Summary

## Priority 1 – Fix Immediately

### F1 – PII Exposure
Move sensitive fields (address, age, education details) from public endpoint to authenticated-only response.

### F2 – Email Change
Require confirmation to old email address before applying email change. Invalidate existing sessions on email change.

## Priority 2 – Fix This Week

### F3 – Rate Limiting
Enable Cloudflare rate limiting rules on API endpoints. Recommended: 60 requests per minute per IP on public endpoints, 20 on auth endpoints.

### F4 – Clickjacking
Add to CloudFront response headers:
```
X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'none'
```

## Priority 3 – Fix This Month

### F5 – DMARC
Update DNS records:
```
_dmarc.gakvetili.ge  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc@gakvetili.ge"
```
Also update SPF from `~all` to `-all`.
