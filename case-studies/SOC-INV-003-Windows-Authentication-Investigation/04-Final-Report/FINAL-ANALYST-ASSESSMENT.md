# Final Analyst Assessment — SOC-INV-003

## Executive summary

A focused review of Windows Security telemetry identified one failed network authentication event targeting the built-in Guest account. The event recorded Logon Type 3 and substatus **0xC0000072**, indicating that the account was disabled when authentication was evaluated. The event did not contain a source IP address.

The investigation reviewed nearby authentication activity, successful Guest logons in the retained seven-day query window, and process-creation telemetry in a defined correlation window. No successful Guest logon or matching process-creation event was identified in those queries. A nearby SYSTEM service logon was reviewed, but no relationship to the failed Guest request was established.

## Findings

1. **Failed network authentication:** Event ID 4625 targeted the built-in Guest account using Logon Type 3.
2. **Account status:** Status 0xC000006E and substatus 0xC0000072 were recorded; the substatus indicates a disabled account.
3. **Attribution limitation:** No source IP address was populated, so the request's origin cannot be determined from this event.
4. **Successful authentication review:** No successful Guest logon was identified in the retained seven-day query window.
5. **Process correlation:** No matching Event ID 4688 was identified in the examined process-creation window.
6. **Nearby event:** A SYSTEM service logon occurred in the surrounding review period, but temporal proximity did not establish causation.

## Preliminary disposition

**Informational — failed network authentication against a disabled Guest account.**

The available evidence does not establish successful access, compromise, brute force, or malicious intent. The origin and intent of the failed request remain undetermined.

## Scope and limitations

This assessment is limited to the retained Windows Security events and the query windows examined. Missing source-address data limits attribution. Absence of a matching Event ID 4688 in the queried window is not proof that the process was never created. The seven-day successful-logon query does not cover the endpoint's entire history. The current Guest account state does not independently establish its historical state; the event substatus provides the evidence for the account state at authentication evaluation.

The caller-process field is not proof of the ultimate source or a user's intent. The nearby SYSTEM service logon is not treated as related without corroborating evidence.

## Actions and impact

The work was read-only. No account settings, Windows services, registry values, or system configurations were changed. No remediation was justified solely by the evidence reviewed.

## Conclusion

The investigation identified a failed network authentication against a disabled Guest account and did not confirm malicious activity within the examined scope. The appropriate disposition is informational, with attribution and broader endpoint status remaining undetermined.

This conclusion must not be interpreted as proof that the endpoint is clean.

## Case context

This report documents a personal Windows lab exercise for defensive learning and portfolio demonstration. It is not a production SOC incident or a professional incident-response engagement.
