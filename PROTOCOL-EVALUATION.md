
# Protocol Evaluation

## Status

- Evaluation status: NOT STARTED
- Candidate framework: MP-SPDZ
- Selected protocol: NONE
- Production use: NOT APPROVED

This document records protocol evaluation.
A framework name alone does not establish security.

## Required Security Model

The target system has three independently operated computation nodes.

The system must tolerate up to one malicious node.

Two colluding nodes are outside the privacy guarantee.

A malicious node may cause the protocol to abort.
An abort must not reveal the complete assignment or cause an invalid result to be accepted.

## Mandatory Checks

For each exact protocol, record:

- Exact protocol name
- MP-SPDZ version or commit
- Official documentation or source reference
- Number of parties
- Honest-majority or dishonest-majority assumption
- Semi-honest or malicious security
- Maximum number of tolerated malicious parties
- Whether malicious behavior is detected
- Whether incorrect outputs can be accepted
- Whether aborts can leak private information
- Randomness generation and bias resistance
- Support for a uniformly random derangement
- Whether each participant can receive only their own result
- Known implementation limitations

## Acceptance Criteria

A candidate is rejected unless its documented security model matches the required threat model.

The protocol must not allow one malicious node to learn the complete assignment.

The protocol must prevent an invalid assignment from being accepted.

The protocol must support verifiable random assignment without self-matches or duplicate recipients.

The implementation must be independently reviewed before production use.

## Current Findings

No protocol has been selected.

No security claim has been verified.

No production implementation is approved.

Official project:
https://github.com/data61/MP-SPDZ

## Decision

Production drawing remains disabled until all mandatory checks pass.
