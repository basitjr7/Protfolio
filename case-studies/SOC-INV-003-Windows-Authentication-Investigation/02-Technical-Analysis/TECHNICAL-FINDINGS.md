# Technical Findings — SOC-INV-003

## 1. Failed authentication

A Windows Security Event ID **4625** recorded a failed authentication attempt against the built-in **Guest** account.

| Field | Observed value | Interpretation |
|---|---|---|
| Event ID | 4625 | Failed logon |
| Target account | Guest | Built-in local Guest account |
| Logon type | 3 | Network logon |
| Status | 0xC000006E | Account restriction-related failure status |
| Substatus | 0xC0000072 | Account disabled |
| Source IP | Not populated | Source address cannot be determined from this event |

The substatus indicates that the account was disabled when authentication was evaluated. It does not identify who or what initiated the request.

## 2. Account review

The current Guest account state was disabled. A current-state query cannot independently prove the account's historical state at the time of the event; the event substatus is the relevant evidence for the authentication decision.

## 3. Authentication correlation

A successful SYSTEM service logon (Event ID 4624, Logon Type 5) was present in the surrounding five-minute review window. Its temporal proximity alone does not establish a relationship to the failed Guest network logon. No causal link was identified.

## 4. Successful Guest logons

No successful Guest logon was identified in the retained seven-day Event ID 4624 query window. This finding is limited to the retained data and query period.

## 5. Process-creation correlation

No matching Event ID 4688 was identified for the process identifier recorded by the failed authentication event within the examined thirty-minute correlation window. This does not prove the process was never created. Process auditing, retention, timing, and process identifier reuse can affect correlation.

## 6. Analyst interpretation

The recorded caller process is an event attribute, not conclusive evidence of the ultimate origin of the request or a user's intent. The missing source IP limits attribution. The available evidence supports a failed network authentication against a disabled account; it does not support a conclusion of brute force, compromise, or malicious intent.

## Preliminary disposition

**Informational — failed network authentication against a disabled Guest account.** No confirmed malicious activity was identified within the examined scope. This is not a declaration that the endpoint is clean.
