# Passwordless Authentication

WebAuthn enrollment, recovery, and policy design.

**Status: design notes and lab plan.** This repository currently contains documentation only. Executable scripts, deployment configuration, and recorded test results have not been published here.

## Engineering approach

1. Define the authentication assurance needed for each application.
2. Evaluate FIDO2/WebAuthn enrollment and user verification against that requirement.
3. Test lost-device recovery and additional authenticator enrollment as security-sensitive paths.
4. Distinguish passwordless email links from phishing-resistant authentication. Okta documents email authentication as susceptible to phishing.
5. Record supported browsers, authenticator configuration, policy decisions, and expected denial behavior.

## Evidence required for a completed lab

- Sanitized configuration and architecture showing trust boundaries.
- Reproducible setup steps with actual dependencies and platform prerequisites.
- Positive and negative test cases with expected and observed results.
- Troubleshooting notes tied to captured evidence.
- Rollback or cleanup steps and known limitations.

No production outcomes or completed test runs are claimed by this plan.

## Technical reference

[Official guidance](https://help.okta.com/oie/en-us/Content/topics/identity-engine/authenticators/configure-email-authenticator.htm) informs this design. It does not certify that the planned lab has been implemented.

[Return to my IAM profile](https://github.com/TechwTre)
