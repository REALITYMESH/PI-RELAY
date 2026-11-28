PI-RELAY | EVENT REGISTRY

Version: 0.1.0
Status: Initial Design

1. Purpose

The Event Registry is the central registration system for unusual real-world events submitted to PI-RELAY.

2. Event Categories

- UAP: Unidentified aerial phenomena.
- SPACE: Space-related observations.
- ENVIRONMENT: Unusual natural phenomena.
- TECHNOLOGY: Unusual technological events.
- SIGNAL: Unusual sounds, signals and electromagnetic observations.
- OTHER: Events that do not fit existing categories.

3. Event Data Structure

Every registered event must contain:

Field| Description
event_id| Unique event identifier
title| Event title
category| Event classification
event_date| Date and time of occurrence
location| Reported geographical location
description| User's account of the event
evidence| Associated files and documentation
submission_date| Registration timestamp
investigation_status| Current investigation stage

4. Investigation Status

- SUBMITTED
- PENDING_REVIEW
- UNDER_INVESTIGATION
- CORROBORATED
- UNVERIFIED
- EXPLAINED
- CLOSED

5. Evidence Requirements

Original uploaded files should be preserved whenever possible.

Evidence must be distinguishable from interpretations and user opinions.

Metadata and source information should be recorded when available.

6. Verification Principles

- Multiple reports do not automatically establish authenticity.
- Independent sources receive greater evidential value.
- Missing information must remain explicitly identified.
- Alternative explanations must be investigated.
- Automated assessments require human oversight.

7. Future Development

The Event Registry will eventually connect to:

- Evidence Vault
- Credibility Engine
- Reality Mesh
- Research Dashboard

---

PI-RELAY | REALITY MESH