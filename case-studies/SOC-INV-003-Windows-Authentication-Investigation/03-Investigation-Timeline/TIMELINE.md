# Investigation Timeline — SOC-INV-003

This timeline summarizes the analytical sequence. Sensitive host identifiers, exact event record identifiers, and private timestamps are omitted from the public release.

| Sequence | Activity | Result |
|---|---|---|
| 1 | Reviewed Windows Security log availability and recent event distribution | Authentication and related security telemetry was available for analysis |
| 2 | Identified a failed authentication event (Event ID 4625) | Built-in Guest account; Logon Type 3 |
| 3 | Examined status and substatus values | Substatus 0xC0000072 indicated a disabled account at authentication evaluation |
| 4 | Reviewed nearby authentication activity | A SYSTEM service logon was observed; no relationship was established |
| 5 | Queried successful Guest logons in the retained seven-day window | No successful Guest logon identified |
| 6 | Queried Event ID 4688 for process-creation correlation in the defined window | No matching event identified |
| 7 | Assessed evidence and limitations | Informational preliminary disposition; origin and intent undetermined |
| 8 | Prepared sanitized public documentation | Raw event evidence and private identifiers excluded |

## Correlation cautions

- Temporal proximity is not proof of causation.
- A missing process-creation event in a limited query window does not prove a process did not exist.
- A seven-day query does not establish the absence of activity outside retained data.
- An event's caller-process field does not independently establish the ultimate source or user intent.

## Outcome

The evidence supports a failed network authentication against a disabled Guest account. No compromise or malicious activity was confirmed within the examined scope.
