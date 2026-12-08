# Passwordless Authentication

A workforce needs stronger resistance to credential phishing without making enrollment, device replacement, and account recovery impractical.

**Status: solution design and lab plan.** Published artifacts currently consist of this project brief. Deployment configuration, executable code, and observed test results are pending.

[Business solution](#business-solution) · [Architecture](#architecture) · [Implementation](#implementation-plan) · [Validation](#validation-matrix) · [Evidence](#evidence-and-business-outcomes)

## Business solution

WebAuthn enrollment, recovery, and policy design.

The intended deliverable is a repeatable lab with documented controls, failure handling, and operational handoff. Benefits described here are objectives, not measured production outcomes.

## Architecture

```mermaid
flowchart LR
    U[User] --> E[Controlled enrollment]
    E --> W[WebAuthn authenticator]
    W --> P[Application authentication policy]
    P --> A[Application]
    R[Recovery verification] --> E
```

*Proposed lab architecture.*

## Engineering decisions

- Choose assurance requirements before selecting authenticators; passwordless does not automatically mean phishing-resistant.
- Treat recovery and additional authenticator enrollment as potential bypass paths.
- Document browser, device, and user-verification requirements along with exceptions.

## Implementation plan

Use a dedicated test environment, synthetic identities, an application you control, and access limited to the work being tested. Record product versions, enabled features, licensing prerequisites, and library versions before execution.

1. Identify a pilot application and define acceptable authentication and recovery outcomes.
2. Record supported browsers/devices and configure lab enrollment and application policies.
3. Enroll synthetic users with FIDO2/WebAuthn and test required user verification.
4. Exercise lost-device recovery and additional authenticator enrollment.
5. Record failed attempts, support steps, and conditions for pausing rollout.

## Validation matrix

All cases below are **planned, not executed**. Record actual results and evidence before marking a case passed.

| Test | Expected result |
|---|---|
| Enrolled user on supported device | Required authentication succeeds |
| Weaker factor offered to protected app | It cannot bypass the required assurance policy |
| Unsupported browser or device | Failure is explained without silent weakening |
| Lost authenticator | Recovery follows the documented verification process |
| Additional authenticator enrollment | Enrollment requires the defined verification controls |

## Troubleshooting and rollback

For each failure, capture the timestamp, sanitized correlation identifier, expected behavior, observed behavior, relevant configuration, hypothesis, corrective change, and retest result. Change one variable at a time.

Before changes, record the baseline and a recovery procedure. Stop the pilot if intended users lose access or a denied case succeeds. Restore the previous configuration, repeat baseline checks, and document residual application sessions or access that require separate cleanup.

## Evidence and business outcomes

Measure pilot enrollment completion, authentication failures by device/browser, recovery completion time, and exception count. Establish a baseline and comparable test conditions before reporting improvement.

A completed implementation should include:

- An environment and configuration inventory with secrets and personal data removed.
- Reproducible setup instructions and any code actually used.
- Test records containing expected and actual results, date, environment, and evidence references.
- A failure investigation showing diagnosis, corrective action, and successful retest.
- An operational handoff covering ownership, recovery, rollback, and cleanup.

Screenshots alone do not establish end-to-end behavior. Pair them with the configuration and test steps needed to reproduce the result.

## References

- [Okta phishing-resistant authentication](https://help.okta.com/oie/en-us/content/topics/identity-engine/authenticators/phishing-resistant-auth.htm)
- [Okta email authenticator limitations](https://help.okta.com/oie/en-us/Content/topics/identity-engine/authenticators/configure-email-authenticator.htm)

## Related IAM projects

- [Okta-MFA-SSO](https://github.com/TechwTre/Okta-MFA-SSO)
- [ID-Federation-SSO](https://github.com/TechwTre/ID-Federation-SSO)
- [OAuth2-OpenID-Connect](https://github.com/TechwTre/OAuth2-OpenID-Connect)

[Return to Tre Dean's IAM portfolio](https://github.com/TechwTre)
