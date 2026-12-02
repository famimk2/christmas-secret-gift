Deployment Architecture

1. Architecture Decision

The existing Google Apps Script project will remain the website entry point.

The organizer will continue using their own Google account to manage the website.

2. Website Responsibilities

Google Apps Script may handle:

* Event information
* Participant joining
* Event status
* Encrypted data transmission
* Public software version information

Google Apps Script must not have access to the complete participant matching or the ability to independently determine all draw results.

3. MPC Infrastructure

The draw computation is intended to use three independently operated infrastructure providers.

Requirements:

* Three independent service providers.
* Separate administrative control.
* A reviewed 2-of-3 MPC protocol.
* No single provider can learn the complete matching.
* No single provider can alter the result undetectably.

Using three projects under one Google account does not satisfy this requirement.

4. Cost Requirements

* Prefer free service tiers.
* No unexpected charges.
* No credit card requirement where possible.
* Free-tier limits and service availability must be checked before deployment.

5. Security Requirements

* Only encrypted participant data may be transmitted to the MPC nodes.
* Private keys must remain under participant control.
* Public transparency records must not expose private event data.
* Provider changes require renewed security verification.

6. Current Status

Google Apps Script remains the planned website entry point.

MPC providers have not yet been selected.

No MPC implementation or security guarantee is currently claimed.

Real-world draws remain disabled until independent verification is complete.
