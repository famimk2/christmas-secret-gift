Security Architecture

1. Purpose

This document defines the security requirements for the Christmas Secret Gift Exchange project.

The system is designed for up to 8 participants.

2. Core Privacy Requirements

* The organizer must not be able to view the complete participant matching.
* Participants must only access their own assigned gift riddle.
* Participant identities and gift riddles must remain private.
* No participant may draw themselves.
* Each submitted riddle may only be assigned once.

3. Cryptographic Design Goals

The intended design requires:

* End-to-end encryption for private participant data.
* Participant-controlled private keys.
* Secure multi-party computation (MPC) or an independently reviewed equivalent protocol.
* Verifiable randomness and verifiable assignment correctness.
* Protection against replay, tampering, and unauthorized access.

These are design requirements, not implemented features.

4. Public Transparency

* Source code must be public.
* Published versions must have verifiable cryptographic fingerprints.
* Public transparency records must not contain private participant data.
* Participants must be able to verify the software version before submitting information.

5. Independent Security Review

Before real-world use, the system requires:

* Independent cryptographic protocol review.
* Independent source code security review.
* Reproducible build verification.
* Verification that the deployed application matches the reviewed source code.
* Privacy and metadata leakage assessment.

6. Current Status

Security architecture is under development.

No real-world draw is authorized until all required security reviews and acceptance tests have passed.
