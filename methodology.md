# Methodology

## Approach

External black-box assessment. Started with no credentials or internal knowledge.

## Phases

### Phase 1 – Reconnaissance
- Subdomain enumeration
- DNS record analysis (A, MX, TXT, DMARC)
- Infrastructure identification (CDN, cloud provider, load balancer)
- JavaScript bundle analysis for endpoint discovery

### Phase 2 – Unauthenticated Testing
- Public API endpoint enumeration
- Security header analysis
- CORS policy testing
- Rate limiting checks
- Clickjacking verification

### Phase 3 – Authenticated Testing
- Test account registration (STUDENT and TEACHER roles)
- JWT structure analysis
- IDOR testing across endpoints
- Mass assignment attempts
- Privilege escalation attempts
- Email change flow testing
- Session management review

### Phase 4 – Reporting
- Finding documentation
- Severity classification (OWASP)
- Remediation recommendations
