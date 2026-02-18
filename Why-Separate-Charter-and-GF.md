# Why Separate Charter and GF

## Decision Summary

**Decision:** Maintain the OCME Charter and the Governance Framework (GF) as separate documents with distinct purposes, audiences, and change authorities.

**Charter:** Legal/government-facing document that establishes what OCME is and why it exists as a nonprofit entity.

**Governance Framework:** Ecosystem operations document that governs how members, colonies, and participants interact within the ecosystem.

**Date:** November 2025 (Phase 1: Governance Architecture Design)

**Status:** Ratified and implemented in GF v1.0

## Context

OCME operates as an Unincorporated Nonprofit Association (UNA) under Wisconsin jurisdiction (EIN: 39-2891712). As the organization formalized its governance for the multi-colony model, a fundamental question arose: should the legal charter and the operational governance framework be combined into a single document, or kept separate?

The Trust over IP Governance Metamodel explicitly distinguishes between an "External Charter" (legal foundation) and a "Primary Document" (governance framework). OCME adopted this separation, but the rationale goes beyond ToIP compliance—it reflects a practical need for different change velocities, different audiences, and different purposes.

## The Two Documents

### The Charter (Legal Foundation)

**Purpose:** Establishes OCME's existence, legal structure, and relationship with government.

**Audience:** State regulators, IRS, legal counsel, courts, potential partners conducting due diligence.

**Contents:**
- Legal entity name and type (Unincorporated Nonprofit Association)
- Jurisdiction (Wisconsin, US)
- Tax-exempt purpose and nonprofit status
- Board of Directors composition and authority
- Dissolution provisions (what happens to assets if OCME ceases to exist)
- Fundamental purpose statement (why OCME exists)
- Basic organizational structure

**Change Authority:** Board of Directors + state filing requirements

**Change Velocity:** Rarely changes. Amendments require legal review, board approval, and potentially state filings. Measured in years between changes.

### The Governance Framework (Ecosystem Operations)

**Purpose:** Governs how the ecosystem actually operates—member rights, colony governance, revenue terms, trust requirements, and decision-making processes.

**Audience:** OCME members (creators, curators, technology providers), Colony IACs, the OCME IAC, the Executive Director, and operational teams.

**Contents:**
- Ecosystem principles and objectives
- Member roles, rights, and obligations
- Colony governance model and extension mechanism
- Revenue distribution framework
- Trust registry requirements
- Dispute resolution procedures
- Controlled documents (policies governing specific domains)
- Colony acceptance criteria and onboarding

**Change Authority:** OCME IAC + Board Approval (for Primary Document); OCME IAC (for controlled documents); Colony IACs (for colony extensions)

**Change Velocity:** Evolves as the ecosystem grows. Amendments follow a defined proposal process (GitHub Issue → Draft → PR → IAC Discussion → Vote). Measured in months between changes.

## Why They Must Be Separate

### 1. Different Audiences, Different Languages

The Charter speaks to government and legal stakeholders in legal language. It answers: "Is this a legitimate nonprofit? What is its tax-exempt purpose? Who is liable?"

The GF speaks to ecosystem participants in operational language. It answers: "How do I participate? What are my rights? How does governance work? How do colonies operate?"

Combining them would force one document to serve two incompatible audiences. Legal counsel reviewing the Charter shouldn't need to parse colony extension mechanisms. Creators reviewing the GF shouldn't need to understand dissolution provisions.

### 2. Different Change Velocities

The Charter changes rarely—perhaps once every several years when fundamental legal structure changes. Modifying it requires legal review, board action, and potentially state filings. This rigidity is intentional; it provides stability for the legal foundation.

The GF changes regularly as the ecosystem evolves. New colonies are added, revenue terms are adjusted, policies are refined, and controlled documents are updated. This flexibility is essential; a growing ecosystem must adapt its governance to match its reality.

If combined, every GF update would require the same legal review process as a Charter amendment. This would either slow ecosystem governance to a crawl or tempt the organization to bypass proper legal review—both unacceptable outcomes.

### 3. Operational Flexibility

The GF delegates specific operational authority to different bodies:
- **OCME IAC** controls universal policies and controlled documents
- **Colony IACs** control colony-specific governance
- **Executive Director** controls operational procedures

This multi-tier delegation requires the GF to evolve independently from the legal charter. When a new colony joins, the GF updates to register the colony extension—this shouldn't require a charter amendment. When the IAC approves a new content management policy, it becomes a controlled document under the GF—not a legal filing.

### 4. Legal Protection Through Separation

The Charter establishes OCME's nonprofit status and legal protections. Mixing operational governance into the Charter could:
- Create legal ambiguity about which provisions are legally binding vs. operationally binding
- Expose operational decisions to legal scrutiny intended for charter-level changes
- Complicate tax-exempt status reviews if operational revenue terms are embedded in the charter document

Separation keeps the legal foundation clean and stable while allowing operational governance to evolve freely.

### 5. ToIP Metamodel Alignment

The ToIP Governance Metamodel explicitly separates the "External Charter" from the "Primary Document" as distinct governance layers. This isn't arbitrary—it reflects a pattern proven across Sovrin, Bedrock, GLEIF vLEI, and other production governance frameworks. The External Charter sits above the Primary Document in the governance hierarchy, providing the legal authority from which the GF derives its legitimacy.

## How They Relate

The Charter and GF are separate but connected through a clear hierarchy:

```
┌─────────────────────────────────────────────────────┐
│  OCME Charter (Legal Foundation)                    │
│  • Establishes OCME as a nonprofit entity           │
│  • Defines board authority                          │
│  • Sets fundamental purpose                         │
│  • AUTHORIZES the Governance Framework              │
└──────────────────────┬──────────────────────────────┘
                       │ authorizes
                       ▼
┌─────────────────────────────────────────────────────┐
│  Governance Framework (Primary Document)            │
│  • Ecosystem principles and operations              │
│  • Member rights and obligations                    │
│  • Colony governance model                          │
│  • Revenue and trust requirements                   │
│  • REFERENCES Charter for legal authority            │
└──────────────────────┬──────────────────────────────┘
                       │ extends
                       ▼
┌─────────────────────────────────────────────────────┐
│  Controlled Documents + Colony Extensions            │
│  • Specific policies (content, payment, trust)      │
│  • Colony-specific governance                       │
│  • INHERIT from GF, COMPLY with Charter             │
└─────────────────────────────────────────────────────┘
```

**Key relationship principles:**
- The Charter **authorizes** the GF to govern ecosystem operations
- The GF **references** the Charter as its source of legal authority
- The GF **must not contradict** the Charter
- The Charter **does not specify** operational governance details
- On conflict between Charter and GF, the Charter prevails

## What Goes Where

| Topic | Charter | Governance Framework |
|---|---|---|
| Legal entity type and status | Yes | References only |
| Tax-exempt purpose | Yes | No |
| Board composition and authority | Yes | References for Governing Authority section |
| Dissolution provisions | Yes | No |
| Jurisdiction and governing law | Yes | References only |
| Ecosystem principles and objectives | No | Yes |
| Member roles, rights, obligations | No | Yes |
| Colony governance model | No | Yes |
| Revenue distribution framework | No | Yes (via controlled documents) |
| Content licensing terms | No | Yes (via controlled documents) |
| Trust registry requirements | No | Yes |
| Dispute resolution | Foundational clause | Detailed procedures |
| IAC structure and authority | No | Yes |
| Amendment procedures | Charter-specific | GF-specific |

## Document Hierarchy in Full Context

This separation sits within the broader five-layer governance architecture:

| Layer | Document | Purpose | Change Authority |
|---|---|---|---|
| **1. Legal Foundation** | OCME Charter | What OCME is, why it's a nonprofit | Board + State Filing |
| **2. Constitutional Framework** | GF Primary Document | How the ecosystem governs itself | OCME IAC + Board |
| **3. Policy Documents** | Controlled Documents | Specific policies (revenue, trust, content) | OCME IAC |
| **4. Colony Governance** | Colony Extensions | Colony-specific governance | Colony IAC |
| **5. Operational** | SOPs, workflows | How to execute governed policies | ED / Operations |

The Charter/GF separation is the boundary between Layer 1 and Layer 2. See [Why Hierarchical vs Flat Structure](./why-hierarchical-vs-flat-structure) for the rationale behind the full hierarchical model.

## Rejected Alternative: Combined Document

A single document combining the Charter and GF was considered and rejected because:

- **Change velocity mismatch** — Legal foundations and operational governance evolve at different rates
- **Audience confusion** — Legal and operational stakeholders need different information
- **Governance bottleneck** — Every operational update would require legal review
- **Legal risk** — Mixing operational terms into a charter document creates ambiguity
- **ToIP non-compliance** — Violates the metamodel's explicit separation of External Charter and Primary Document
- **Scalability** — As colonies are added and policies evolve, the combined document would become unwieldy

## Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-02-18 | Initial design decision document |
