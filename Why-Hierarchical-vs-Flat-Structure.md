# Why Hierarchical vs Flat Structure

## Decision Summary

**Decision:** Adopt a hierarchical governance structure using the ToIP Extensions mechanism, with OCME as the coordinating layer and colonies as governed extensions underneath.

**Rejected Alternative:** Flat (heterarchical) "ecosystem of ecosystems" model where colonies operate as independent peer ecosystems with external bridges.

**Date:** November 2025 (Phase 1: Governance Architecture Design)

**Status:** Ratified and implemented in GF v1.0

## Context

As OCME evolved from a single-colony organization (music videos via AIMVS) to a multi-colony ecosystem supporting music videos, gaming, news media and more, a fundamental architectural question arose: how should governance scale across content verticals?

Two models were considered:

1. **Hierarchical (One Ecosystem)** — OCME sits at the top as a coordinating layer. Colonies exist as governed extensions underneath, sharing a unified trust layer, identity system, and governance framework.

2. **Flat / Heterarchical (Ecosystem of Ecosystems)** — Each colony operates as an independent peer ecosystem with its own trust registry. Interoperability between colonies requires credential translation layers and external bridges. This model is described in the Ayra white paper and is strictly heterarchical.

The decision needed to account for creator experience, governance coherence, technical scalability, and alignment with the Trust over IP (ToIP) Governance Metamodel that OCME had already adopted.

## Options Considered

### Option A: Hierarchical Structure (Selected)

OCME serves as the central coordinating layer with colonies as extensions.

```
OCME (Coordinating Layer)
├── Universal Governance (Sections 1-11)
├── Universal Controlled Documents (Section 12.1)
└── Colony Extensions (Section 12.2)
    ├── Music Video Colony Extension
    ├── Gaming Colony Extension
    └── News Colony Extension
```

**Characteristics:**
- Single unified trust layer across all colonies
- One creator identity (DID) works everywhere
- No credential translation needed between colonies
- Built-in interoperability
- One governance framework with colony-specific extensions
- OCME IAC maintains coherence; Colony IACs handle domain-specific governance

### Option B: Flat / Heterarchical Structure (Rejected)

Each colony operates as an independent ecosystem with external bridges.

```
Music Video Ecosystem ←→ Bridge ←→ Gaming Ecosystem
         ↕                                    ↕
      Bridge                              Bridge
         ↕                                    ↕
News Ecosystem ←→ Bridge ←→ [Future Ecosystem]
```

**Characteristics:**
- Multiple separate trust registries as peers
- Credentials require translation/bridges between systems
- Creators manage multiple identities across ecosystems
- Each ecosystem maintains independent governance
- Interoperability achieved through external agreements

## Decision Rationale

The hierarchical model was selected for the following reasons:

- **Scalability**
	- The hierarchical structure supports dozens of colonies without bloating the OCME Primary Document. New colonies are registered in Section 12.2 and maintain their own extension documents. In the flat model, every new colony-specific controlled document would require a main document update—this doesn't scale.
- **Colony Autonomy**
	- Colonies manage their own controlled document schedules via Colony IACs. A Colony IAC can update colony-specific documents (content definitions, quality standards, curator requirements) without requiring OCME IAC approval. This preserves colony independence while maintaining universal alignment.
- **Clean Separation**
	- Universal governance (principles, member rights, trust requirements) is clearly separated from colony-specific governance (content definitions, quality standards, business models). This delineation prevents confusion about which rules apply universally versus locally.
- **Independent Versioning**
	- Colony extensions version independently from the OCME Primary Document. The Music Video Colony Extension can release v2.0 while the OCME Primary remains at v1.0. In a flat model, version coordination across independent ecosystems becomes a significant governance burden.
- **Faster Updates**
	- Colony IACs can update colony-specific controlled documents without OCME IAC approval (subject to compliance review). Gaming content definitions can evolve at gaming speed; news standards can evolve at news speed. The flat model would require cross-ecosystem governance negotiations for any changes affecting interoperability.
- **ToIP Compliance**
	- The hierarchical model directly leverages the ToIP Governance Metamodel's Section 11 (Extensions) mechanism. This is the standard pattern for federated governance within ToIP-compliant ecosystems. The three-tier model (Primary Document → Controlled Documents → Extensions) is proven across Sovrin, Bedrock, and GLEIF vLEI implementations.
- **Creator Experience**
	- A creator joins OCME once, receives one DID, and participates across any colony. No managing multiple identities. No credential translation between systems. A music video creator who also makes gaming content uses the same identity, the same credentials, and the same reputation across both colonies. The flat model would require creators to maintain separate identities in each ecosystem.
- **Coherent Governance**
	- One framework with colony-specific extensions is simpler and more maintainable than multiple competing governance systems trying to align. The hierarchical model produces coherent governance—universal principles inherited by all colonies, with domain-specific customization where needed.

## What This Means in Practice

### Document Hierarchy

| Document Layer | ToIP Structure | OCME Implementation | Change Authority |
|---|---|---|---|
| **Legal Foundation** | External Charter | OCME Non-Profit Charter | Board + State Filing |
| **Constitutional Framework** | Primary Document | OCME GF Primary Document (Sections 1-13) | OCME IAC + Board Approval |
| **Policy Documents** | Controlled Documents | Universal Policies (Section 12.1) | OCME IAC |
| **Colony-Specific Governance** | Extensions (Section 11) | Colony GF Extensions (Section 12.2) | Colony IAC (with OCME IAC compliance review) |
| **Operational Procedures** | Outside ToIP scope | SOPs, workflows, implementation guides | ED / Operational Teams |

### Colony Extension Structure

Each Colony Extension is a complete ToIP-compliant Primary Document that explicitly inherits and references the OCME Primary Document in its foundational sections:

```
Colony Governance Extension
├── Sections 1-11: Colony-specific governance (inherits OCME Primary)
└── Section 12: Colony Controlled Documents (managed by Colony IAC)
    ├── Content Definitions
    ├── Quality Standards
    ├── Curator Requirements
    └── Revenue Split Sheet
```

### Change Management

- **OCME IAC** votes on: changes to the Primary Document, universal controlled documents, adding/removing colonies, and colony compliance reviews
- **Colony IAC** votes on: changes to the colony extension document and colony-specific controlled documents (must maintain compliance with OCME Primary)

## Key Distinction: Governed vs. Operational

This decision also established the boundary between governed and operational documents:

- **Governed Documents** (Charter → Colony Extensions): Define POLICY — *what* can happen, *who* decides, *what* member rights exist
- **Operational Documents** (SOPs, workflows): Define PROCEDURE — *how* to execute already-governed policies using current tools/systems

See [When and What to Govern](./OCME-When-and-what-to-Govern) for the full analysis of this boundary.

## Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Colony feels constrained by universal requirements | Colony delegation boundaries clearly defined; colonies have autonomy over domain-specific matters |
| OCME becomes a bottleneck for colony governance | Colony IACs operate independently for colony-specific changes; OCME IAC only involved for compliance review |
| Universal principles don't fit a specific content vertical | Extensions mechanism allows colonies to customize within guardrails; escalation path exists for exceptions |
| Hierarchical structure creates power concentration | OCME's role is neutral facilitator (5% revenue share); governance is stakeholder-driven through IAC structure |

## Precedents and References

- **ToIP Governance Metamodel V1.0** (December 2021): Defines the 13-section Primary Document structure and Extensions mechanism that OCME adopts
- **Sovrin Governance Framework (SGF V3.1)**: Demonstrates hierarchical model with Domain-Specific Governance Frameworks (DSGFs) extending the Ecosystem Governance Framework
- **GLEIF vLEI**: Most comprehensive ToIP implementation with 24+ documents governing global legal entity identification, using the same three-tier hierarchy
- **Bedrock Business Utility**: Uses modular document architecture with clear membership tiers
- **Ayra White Paper**: Describes the heterarchical "ecosystem of ecosystems" model that OCME considered and rejected for this use case

## Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 2025-11-07 | Decision made during Phase 1: Governance Architecture Design |
| 1.1 | 2025-12-11 | Presented publicly at LFDT Ecosystem and Governance WG |
| 1.2 | 2026-02-18 | Formalized as Design Decision document for GitHub Wiki |
