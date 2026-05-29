# F2 – Email Change Without Verification

**Severity:** High  
**Type:** Broken Authentication / Account Takeover Risk  
**OWASP:** A07:2021 – Identification and Authentication Failures

## Description

The email change endpoint accepts a new email address and updates it immediately without sending a confirmation to the old email address. This means anyone with an active session can change the account email without proving ownership of the original address.

## Affected Endpoint

```
PUT /api/v1/teachers/me/my-page/email
Body: {"email": "newemail@example.com"}
```

## Response

```json
{
  "email": "newemail@example.com",
  "emailVerified": false
}
```

## Impact

If an attacker gains temporary access to a session token (via XSS, token theft, or shared device), they can permanently change the account email, locking the legitimate owner out of their account.

## Observed Behavior

- Email changes immediately in the system
- No confirmation sent to original email
- Original owner loses login access if email is changed

## Recommendation

- Send confirmation link to the **old** email before applying the change
- Invalidate all existing sessions after email change
- Require current password confirmation before email change
