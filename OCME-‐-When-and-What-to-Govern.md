# OCME - When and What to Govern

## Overview
As we dive into the governance of the OCME we need to have understand what is in scope and what is out. What kind of topics and documents do we need to create and protect via public documentation, and voting? When does this protection become a hinderance to ecosystem operations. 

### What Requires Governance Control (IAC Vote)?

Controlled Documents should be limited to things that affect:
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
  - How to Process a Payment in Stripe - SOP for executing already-governed payment terms
  - Creator Onboarding Workflow - tactical steps for onboarding (policy already governed)
  - How to Update the Governance Framework (GF Update SOP) - procedural steps (Using GitHub vs another tool)
  - Newsletter Writing Process - operational workflow

The test: If the tooling changed (Stripe → another processor), would you need an IAC vote? No - you'd just update the SOP. The payment policy (governed) stays the same; the procedure (operational) changes.

Your Example: Content Policy

`03_Archives/OCME Edit Deactivate and Delete Content Policy.md`

Question to ask: Does this define:
- Policy (WHAT content can be deleted and WHO decides) → Controlled Document (requires IAC vote)  
- Procedure (HOW to technically delete content in the platform) → Operational Document (ED authority)

If it's mostly policy, it should be a Controlled Document. If it's mostly procedure, it should be operational.

### Document Hierarchy

1. OCME Charter (legal foundation)
     └─ Change: Board + state filing
2. OCME Primary GF (governance principles)
     └─ Change: OCME IAC vote
3. Colony Extensions (colony-specific governance)
     └─ Change: Specific Colony IAC vote (with OCME IAC compliance review)
4. Controlled Documents (policies affecting rights/ trust/ obligations)
     └─ Change: OCME IAC or Colony IAC vote (depending on scope)
     Examples:
     - Code of Conduct
     - Content Moderation Policy
     - Payment Terms
     - Trust Registry Specs
     - Dispute Resolution Framework
     - Legal Agreements Templates
5. Operational Documents (procedures for executing policy)
     └─ Change: ED or delegated operational authority
     Examples:
     - Payment processing SOPs
     - Onboarding workflows
     - GF Update SOP
     - Newsletter processes
     - Technical implementation guides

### Document Structure

| Document Layer             | ToIP Structure       | OCME Implementation                 | Change Authority       |
| -------------------------- | -------------------- | ----------------------------------- | ---------------------- |
| Legal Foundation           | External Charter     | OCME Non-Profit Charter             | Board + State Filing   |
| Constitutional Framework   | Primary Document     | OCME GF Primary Document            | OCME IAC               |
| Colony-Specific Governance | Extensions           | Colony GF Extensions                | Colony Specific IAC    |
| Policy Documents           | Controlled Documents | Rights/ Trust/ Obligations Policies | OCME/Colony IAC        |
| Operational Procedures     | Outside ToIP scope   | SOPs, workflows, help guides        | ED / Operational Teams |

