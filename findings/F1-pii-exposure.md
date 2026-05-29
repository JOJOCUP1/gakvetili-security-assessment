# F1 – Unauthenticated PII Exposure

**Severity:** High  
**Type:** Broken Access Control / Information Disclosure  
**OWASP:** A01:2021 – Broken Access Control

## Description

The public teacher profile endpoint returns sensitive personal data without requiring authentication. While basic catalog information (name, subject, district, price) is legitimately public, the detailed endpoint exposes additional sensitive fields.

## Affected Endpoint

```
GET /api/v1/public/teachers/{teacherId}
```

## Exposed Data (Without Authentication)

- Exact home address (street and building)
- Age
- University name and faculty
- Travel coverage area

## What Is Correctly Public

- Display name (first name, last initial)
- Subject and price
- District/area
- Rating and reviews

## Impact

Any unauthenticated user or automated script can retrieve home addresses of all teachers on the platform. This creates privacy risks including potential stalking or physical harm scenarios.

## Root Cause

API response returns full database model instead of a filtered public DTO. Sensitive fields are not excluded from unauthenticated responses.

## Recommendation

- Create separate public and private DTOs for teacher profiles
- Move `address`, `age`, `educations` to authenticated-only response
- Apply field-level access control based on caller role
