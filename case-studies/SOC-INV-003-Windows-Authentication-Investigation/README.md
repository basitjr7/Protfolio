# SOC-INV-003: Windows Authentication Investigation

**Case type:** Defensive Windows Security Event Log investigation  
**Environment:** Personal Windows lab  
**Disposition:** Informational — failed network authentication against a disabled Guest account  
**Status:** Documentation complete

## Case overview

This case study documents a focused review of Windows Security telemetry following a failed network authentication event. The investigation examined the event details, relevant authentication activity in the surrounding time window, retained successful Guest logons, and available process-creation telemetry.

The work was performed on a personally controlled lab endpoint. This is a learning exercise, not a production SOC incident or a client engagement.

## Key findings

- One failed authentication event (Windows Event ID **4625**) targeted the built-in **Guest** account.
- The event recorded **Logon Type 3**, indicating a network logon attempt.
- The status and substatus values were **0xC000006E** and **0xC0000072**; the latter indicates that the account was disabled when authentication was evaluated.
- The event did not provide a source IP address.
- No successful Guest logon was identified in the retained seven-day query window.
- A nearby successful SYSTEM service logon was reviewed, but no relationship to the failed Guest authentication was established.
- No matching process-creation event (Event ID **4688**) was found in the examined correlation window.

## Preliminary assessment

**Informational — failed network authentication against a disabled Guest account.**

The reviewed telemetry did not establish a successful Guest logon, compromise, or malicious activity. The available evidence is insufficient to identify the origin or intent of the request. The caller process recorded in an event does not, by itself, establish the ultimate source or a user's intent.

This assessment is limited to the events and time windows examined. It is not a declaration that the endpoint is clean.

## Investigation workflow

1. Confirm the Windows Security log was available and identify relevant authentication events.
2. Review the failed authentication event's account, logon type, status, substatus, workstation, source-address, and process fields.
3. Search for nearby authentication events without assuming that temporal proximity proves causation.
4. Check for successful Guest logons in the retained query window.
5. Review available process-creation telemetry for a matching process identifier in the defined time window.
6. Document findings, limitations, and a cautious preliminary disposition.

## Scope and limitations

- The investigation focused on a single failed authentication event and a limited surrounding time window.
- The source IP was not populated in the event.
- The absence of a matching Event ID 4688 in the queried window does not prove that the process was never created; relevant auditing may not have been enabled or retained, or the process may have started outside the window.
- The seven-day successful-logon query does not represent the endpoint's entire history.
- The current disabled state of the Guest account does not independently establish its historical state; the event's substatus is the evidence for the account state at authentication evaluation.
- The nearby SYSTEM service logon was not shown to be related to the failed Guest request.

## Evidence handling and privacy

The public release contains sanitized analytical documentation only. Raw event XML, account SIDs, host identifiers, event record identifiers, local file paths, and internal integrity records are intentionally excluded. Original evidence was retained separately in the private lab case directory. No account or system configuration changes were made during this investigation.

## Learning outcomes

- Interpreting Windows authentication failure telemetry.
- Distinguishing network logon type from interactive logon activity.
- Using status and substatus codes as evidence rather than guessing intent.
- Correlating events cautiously and avoiding unsupported causal conclusions.
- Writing a defensible analyst assessment with explicit scope and limitations.

## Disclaimer

This is a personal defensive lab exercise for educational and portfolio purposes. It does not represent a production SOC deployment, a customer incident, or a professional incident-response engagement.
