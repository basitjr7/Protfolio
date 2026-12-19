# Case Summary — SOC-INV-003

**Investigation:** Windows Authentication Investigation  
**Category:** Endpoint Security / Windows Authentication  
**Environment:** Personal Windows lab  
**Assessment:** Informational  
**Activity:** Defensive, read-only review

## Objective

Review a failed Windows network authentication event, determine what the available authentication and process telemetry supports, and document a cautious preliminary assessment.

## Trigger

A Windows Security Event ID 4625 recorded a failed network authentication targeting the built-in Guest account.

## Principal observations

- Logon Type 3 (network).
- Status: 0xC000006E.
- Substatus: 0xC0000072, indicating a disabled account at authentication evaluation.
- No source IP address was populated in the event.
- No successful Guest logon was found in the retained seven-day query window.
- A nearby SYSTEM service logon was examined, but a relationship was not established.
- No matching Event ID 4688 was identified in the examined process-creation correlation window.

## Preliminary disposition

**Informational — failed network authentication against a disabled Guest account.**

The examined evidence did not confirm compromise or malicious activity. The origin and intent of the request remain undetermined. This is a bounded assessment, not proof that the endpoint is clean.

## Handling

The original event evidence and internal integrity records remain outside this public release. Public documentation is sanitized and contains no raw XML or private endpoint identifiers. No system or account configuration was changed.

## Context

This is an educational investigation performed in a personally controlled Windows lab, not a production SOC incident.
