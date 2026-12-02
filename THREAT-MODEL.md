Threat Model

1. System Overview

The system supports an anonymous gift exchange for up to 8 participants.

The organizer manages the event but must not learn the complete assignment.

2. Protected Information

* Participant identities
* Submitted gift riddles
* Participant passwords
* Private keys
* Complete assignment mapping
* Individual draw results before authorized retrieval

3. Potential Threats

Organizer

The organizer may have administrative access to the website and hosting account.

The system must not rely on the organizer voluntarily keeping the assignment secret.

Malicious Website Operator

A website operator may attempt to replace the published application with modified code.

Participants must have a way to verify the application version independently.

Malicious Participant

A participant may attempt to submit malformed data, access another participant’s result, or manipulate the draw.

Colluding Infrastructure Providers

Multiple infrastructure providers may cooperate to obtain private information.

The security design must explicitly state its trust assumptions and collusion threshold.

Network and Metadata Exposure

Network logs, timestamps, IP addresses, and access patterns may reveal information even when message contents are encrypted.

4. Required Defenses

* End-to-end encryption
* Independent software version verification
* Cryptographically secure randomness
* Verifiable assignment correctness
* Protection against replay and tampering
* Separation of administrative and cryptographic privileges
* Explicit protection against unauthorized result access

5. Trust Assumptions

The final design must identify:

* Which parties must be trusted
* How many parties may collude without compromising privacy
* What happens if a cryptographic node becomes unavailable
* Whether the organizer can alter the client application
* How participants verify the application they use

6. Security Limitations

Public source code and transparency logs alone do not prove that a deployed application is safe.

Independent protocol review, source code review, reproducible builds, and deployment verification are required.

7. Current Status

This threat model is a preliminary design document.

The security guarantees have not yet been implemented or independently verified.
