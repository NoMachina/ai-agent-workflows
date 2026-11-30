# Support Triage Agent

Reads incoming support tickets, classifies (hardware / M365 / network / access),
drafts a first-response with likely fix steps, and flags anything needing
escalation to a human with the right context attached.

**Guardrails:** never sends to the user directly — always human-reviewed.
Never pastes logs containing PII. Cites the KB article it used.
