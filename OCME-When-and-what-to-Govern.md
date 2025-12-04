# OCME - When and What to Govern
---

## Overview
As we dive into the governance of the OCME we need to have understand what is in scope and what is out. What kind of topics and documents do we need to create and protect via public documentation, and voting? When does this protection become a hinderance to ecosystem operations. 

### What Requires Governance Control?

Governance Control should be limited to things that affect:
- Member rights (can I be banned? what are my voting rights?)
- Trust decisions (who can issue credentials? who gets paid?)
- Legal obligations (contracts, liability, compliance)
- Technical interoperability (standards other systems rely on)
- Financial terms (revenue splits, payment terms)

Examples that SHOULD be Controlled Documents:
- Code of Conduct - defines bannable offenses (affects member rights)
- Content Moderation Policy - what content gets removed (affects creator rights)
- Payment Terms and Schedules - when/how creators get paid (financial obligation)
- Trust Registry Technical Specification - other systems depend on this
- Dispute Resolution Framework - how conflicts get resolved (affects rights)

### What Can Be Delegated to ED/Operational Authority?

Operational Documents = "how to execute already-governed policies"

  Examples that SHOULD NOT be Controlled Documents:
  - How to process a payment in Stripe - SOP for executing already-governed payment terms
  - Creator onboarding workflow - tactical steps for onboarding (policy already governed)
  - How to update the Governance Framework (GF Update SOP) - procedural steps (Using GitHub vs another tool)
  - Newsletter writing process - operational workflow

The test: If the tooling changed (Stripe → another processor), would you need an IAC vote? No - you'd just update the SOP. The payment policy (governed) stays the same; the procedure (operational) changes.

Question to ask: Does this define:
- Policy (WHAT content can be deleted and WHO decides) → Controlled Document  
- Procedure (HOW to technically delete content in the platform) → Operational Document 

If it's mostly policy, it should be a Controlled Document. If it's mostly procedure, it should be operational.

### Document Hierarchy

1. OCME Charter (legal foundation) <br>
     └─ Change: Board + state filing
2. OCME Primary GF (governance principles)<br>
     └─ Change: OCME IAC vote + Board approval
3. Controlled Documents (policies affecting rights/ trust/ obligations)<br>
     └─ Change: OCME IAC vote
     Examples:
     - Code of Conduct
     - Content Moderation Policy
     - Payment Terms
     - Trust Registry Specs
     - Dispute Resolution Framework
     - Legal Agreements Templates
4. Colony Extensions (colony-specific governance)<br>
     └─ Change: Specific Colony IAC vote (with OCME IAC compliance review)
5. Operational Documents (procedures for executing policy)<br>
     └─ Change: ED or delegated operational authority
     Examples:
     - Payment processing SOPs
     - Onboarding workflows
     - GF Update SOP
     - Newsletter processes
     - Technical implementation guides

### Document Structure

| Document Layer  | ToIP Structure       | OCME Implementation       | Change Authority          |
| ------------------------ | -------------- | ------------------- | ---------------- |
| Legal Foundation           | External Charter     | OCME Non-Profit Charter             | Board + State Filing      |
| Constitutional Framework   | Primary Document     | OCME GF Primary Document            | OCME IAC + Board Approval |
| Policy Documents           | Controlled Documents | Rights/ Trust/ Obligations Policies | OCME IAC                  |
| Colony-Specific Governance | Extensions           | Colony GF Extensions                | Colony Specific IAC       |
| Operational Procedures     | Outside ToIP scope   | SOPs, workflows, help guides        | ED / Operational Teams    |

