MPC Protocol Requirements

1. Project Goal

Build a private gift-exchange draw system for up to 8 participants.

The system must prevent the organizer from learning the complete participant matching.

2. Required Security Model

The intended architecture uses three independently operated MPC nodes.

Requirements:

* Three different infrastructure providers.
* Independent administrative control.
* No single node can learn the complete matching.
* The protocol must define its security guarantees against malicious participants and compromised nodes.
* The protocol must detect or prevent unauthorized result manipulation.
* Security guarantees must be documented and independently reviewed.

The system must explicitly state how many compromised or colluding nodes it can tolerate.

3. Draw Requirements

The protocol must ensure:

* No participant draws themselves.
* Every submitted clue is assigned at most once.
* Every eligible participant receives exactly one result.
* Withdrawn participants are excluded before the draw is locked.
* The draw cannot be changed after confirmation.
* The organizer cannot obtain the complete matching.

4. Participant Privacy

* Participant clues must be protected during transmission and computation.
* Each participant can retrieve only their own result.
* Other participants’ results must remain private.
* The organizer must not have access to a complete decryption key.
* Passwords must not be stored in plaintext.

5. Candidate Framework Evaluation

MP-SPDZ is a candidate framework for evaluation.

It must not be considered approved until the following are verified:

* A suitable three-party protocol exists.
* Its malicious-security guarantees match the threat model.
* Its implementation supports the required draw operation.
* Its deployment requirements are compatible with independent cloud providers.
* Its security assumptions and limitations are documented.
* Independent security review is completed.

Other frameworks may be considered if they meet the same requirements.

6. Acceptance Criteria

The implementation must pass:

* Privacy tests.
* Correctness tests.
* Malicious-node tests.
* Collusion-resistance tests within the stated threat model.
* Replay and tampering tests.
* Participant-only result retrieval tests.
* Independent security review.

7. Current Status

No MPC protocol has been selected or approved.

No production MPC implementation exists.

Real-world draws remain disabled until all acceptance criteria are satisfied.
