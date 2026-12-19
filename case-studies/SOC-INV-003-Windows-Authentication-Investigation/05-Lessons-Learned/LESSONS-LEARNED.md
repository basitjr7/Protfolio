# Lessons Learned — SOC-INV-003

## 1. Interpret authentication fields together

Event ID 4625 identifies a failed logon, while Logon Type 3 indicates network authentication. Status and substatus values add important context. In this case, substatus **0xC0000072** indicated that the Guest account was disabled when authentication was evaluated.

## 2. Do not confuse an event with attribution

The event did not include a source IP address. Without that field or other corroborating telemetry, the request's origin cannot be established. A caller-process field should not be treated as proof of the ultimate source or a user's intent.

## 3. Correlation requires more than proximity

A SYSTEM service logon appeared near the failed Guest event. The timing justified review, but did not prove that the events were related. Correlation should be supported by matching identities, logon identifiers, process details, network information, or other relevant evidence.

## 4. State query boundaries explicitly

No successful Guest logon was found in the retained seven-day query window. This is a bounded finding, not a claim about the endpoint's complete history.

## 5. Treat missing telemetry carefully

No matching Event ID 4688 was identified in the examined process-creation window. That absence does not prove the process was never created. Auditing configuration, retention, query boundaries, and process identifier reuse can affect results.

## 6. Separate facts from hypotheses

The supported fact is a failed network authentication against a disabled Guest account. The evidence does not establish brute force, malicious intent, successful access, or compromise. A useful analyst report states what is known, what remains unknown, and why.

## 7. Preserve evidence and avoid unnecessary changes

The original event evidence was retained separately. The investigation was read-only, and no account or system settings were changed. The public case study excludes raw event XML and private identifiers.

## 8. Communicate a defensible disposition

An informational disposition is appropriate when the available evidence supports a limited, non-confirmatory finding. It should not be inflated into a compromise claim or a declaration that the endpoint is clean.

## Next learning steps

- Practice interpreting additional Windows authentication and account-management events.
- Build stronger correlation using logon IDs, process IDs, and network telemetry where available.
- Validate audit policy and event retention assumptions in a controlled lab.
- Continue writing concise reports that distinguish evidence, inference, and limitations.

## Disclaimer

This case study is a personal defensive lab exercise for educational purposes, not a production incident.
