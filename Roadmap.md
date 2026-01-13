# OCME Governance Framework Review - 2025
---
## Project Overview
A comprehensive review and restructuring of OCME's governance framework to ensure clarity, correctness, and scalability for a colony based ecosystem model.

## Objectives
1. **Documentation Audit**: Review all existing governance pages for clarity and correctness
2. **Ecosystem Structure**: Design how colonies govern themselves and integrate their documents into OCME
3. **Communication Strategy**: Establish clear methods for communicating governance updates to membership

## Documents Structure

| Document Layer             | ToIP Structure          | OCME Implementation                              | Change Authority                             |
| -------------------------- | ----------------------- | ------------------------------------------------ | -------------------------------------------- |
| Legal Foundation           | External Charter        | OCME Non-Profit Charter                          | Board + State Filing                         |
| Constitutional Framework   | Primary Document        | OCME GF Primary Document (Sections 1-13)         | OCME IAC + Board Approval                    |
| Policy Documents           | Controlled Documents    | Rights/Trust/Obligations Policies (Section 13.1) | OCME IAC                                     |
| Colony-Specific Governance | Extensions (Section 11) | Colony GF Extensions (Section 13.2)              | Colony IAC (with OCME IAC compliance review) |
| Operational Procedures     | Outside ToIP scope      | SOPs, workflows, implementation guides           | ED / Operational Teams                       |

**Key Distinction**:
- **Governed Documents** (Charter → Colony Extensions): Define POLICY - *what* can happen, *who* decides, *what* member rights exist
- **Operational Documents** (SOPs, workflows): Define PROCEDURE - *how* to execute already-governed policies using current tools/systems

**Documents**
- [[OCME_Governance_Framework_v1.0_DRAFT]]
- 

### Document Structure Decision

**Decision**: Hierarchical document structure using ToIP Extensions mechanism

**Rationale**:
- **Scalability**: Supports dozens of colonies without OCME Primary Document bloat
- **Colony Autonomy**: Colonies manage their own controlled document schedules via Colony IACs
- **Clean Separation**: Universal vs. colony-specific governance clearly delineated
- **Independent Versioning**: Colony extensions version independently from OCME Primary
- **Faster Updates**: Colony IACs update colony-specific docs without OCME IAC approval
- **ToIP Compliance**: Leverages Section 11 (Extensions) mechanism for federated governance

**Rejected Alternative**: Flat list of all controlled documents across all colonies in OCME Primary
- Reasons: Doesn't scale, new controlled colony docs require Main Document Update

**Implementation Structure Example**:

```
OCME Governance Framework (Primary Document)
├── Sections 1-11: Universal governance principles (all colonies inherit)
├── Section 12.1: Universal Controlled Documents (managed by OCME IAC)
│   ├── CD-001: OCME Glossary
│   ├── CD-002: OCME Risk Assessment
│   ├── CD-003: Universal Payment Terms and Schedules
│   ├── CD-004: Trust Registry Technical Specification
│   ├── CD-005: Universal Legal Agreements Template
│   ├── CD-006: Data Protection and Privacy Policy
│   ├── CD-007: Cross-Colony Interoperability Standards
│   └── CD-008: Dispute Resolution Framework
│
└── Section 12.2: Recognized Colony Extensions (registry of colonies)
    │
    ├── Music Video Colony GF Extension (Primary Document for MV Colony)
    │   ├── Sections 1-11: MV-specific governance (inherits OCME Primary)
    │   └── Section 12: MV Colony Controlled Documents (managed by MV IAC)
    │       ├── CD-MV-001: Music Video Content Definitions
    │       ├── CD-MV-002: Music Video Quality Standards
    │       ├── CD-MV-003: AIMVS Showrunner Agreement
    │       ├── CD-MV-004: Music Video Curator Requirements
    │       └── CD-MV-005: Music Video Revenue Split Sheet
    │
    ├── Gaming Colony GF Extension (Primary Document for Gaming Colony)
    │   ├── Sections 1-11: Gaming-specific governance (inherits OCME Primary)
    │   └── Section 12: Gaming Colony Controlled Documents (managed by Gaming IAC)
    │       ├── CD-GAME-001: Gaming Content Definitions
    │       ├── CD-GAME-002: Game Quality Standards
    │       ├── CD-GAME-003: Gaming Platform Integration Specifications
    │       ├── CD-GAME-004: Gaming Curator Requirements
    │       ├── CD-GAME-005: Gaming Revenue Split Sheet
    │       └── CD-GAME-006: Gato Commercial Agreement
    │
    └── News Colony GF Extension (Primary Document for News Colony)
        ├── Sections 1-11: News-specific governance (inherits OCME Primary)
        └── Section 12: News Colony Controlled Documents (managed by News IAC)
            ├── CD-NEWS-001: News Content Definitions
            ├── CD-NEWS-002: Journalistic Standards
            ├── CD-NEWS-003: News Curator Requirements
            └── CD-NEWS-004: Trust Source Media Agreement
```

**Section 12.2 Format in OCME Primary Document**:

```markdown
12.2 Colony Governance Extensions

Each OCME colony extends this Primary Document through a Colony Governance Extension
that inherits all universal requirements while defining colony-specific governance.

The following Colony Governance Extensions are recognized by OCME:

- GF-EXT-MV: Music Video Colony Governance Extension
  - Governing Authority: Music Video Colony IAC
  - Primary Document DID: did:web:ocme.org:colonies:music-video:gf
  - Status: Active

- GF-EXT-GAME: Gaming Colony Governance Extension
  - Governing Authority: Gaming Colony IAC
  - Primary Document DID: did:web:ocme.org:colonies:gaming:gf
  - Status: Active

- GF-EXT-NEWS: News Colony Governance Extension
  - Governing Authority: News Colony IAC
  - Primary Document DID: did:web:ocme.org:colonies:news:gf
  - Status: In Development

Each Colony Governance Extension maintains its own Schedule of Controlled Documents
in Section 12 of its extension document.
```

**Change Management Implications**:
- **OCME IAC** votes required for:
  - Changes to OCME Primary Document (Sections 1-11)
  - Changes to Universal Controlled Documents (Section 12.1)
  - Adding/removing recognized colonies (Section 12.2)
  - Colony extension compliance review (if challenged)

- **Colony IAC** votes required for:
  - Changes to Colony Extension Document (Sections 1-11 of colony doc)
  - Changes to Colony Controlled Documents (Section 12 of colony doc)
  - Must maintain compliance with OCME Primary Document

**Key Design Principle**: Each Colony Extension is a **complete ToIP-compliant Primary Document** for that colony, but explicitly inherits and references the OCME Primary Document in its foundational sections.

### GitHub Wiki Structure

**Purpose**: Provide context, history, and guidance without cluttering the canonical governance documents.

**Navigation Pattern**: Two-level hierarchy using index pages
- **Home Page** → Links to section index pages
- **Index Pages** → Link to all content pages in that section
- **Content Pages** → Individual documents (meeting notes, guides, design decisions)

**Wiki Sections**:

| Section              | Index Page            | Content Pages                                                                                        | Purpose                                           |
| -------------------- | --------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| **Meeting Notes**    | `Meeting-Notes.md`    | `Meeting-Notes---2025-11-06-Orbital-Colonies.md`<br>`Meeting-Notes---2025-10-15-IAC.md`              | Historical record showing how decisions were made |
| **Design Decisions** | `Design-Decisions.md` | `Design-Decisions---Why-Hierarchical-Structure.md`<br>`Design-Decisions---Colony-Extension-Model.md` | Rationale behind governance choices               |
| **Guides**           | `Guides.md`           | `Guides---How-to-Start-Colony.md`<br>`Guides---How-to-Propose-Change.md`                             | How-to documentation for participation            |
| **FAQs**             | `FAQs.md`             | Topic-specific FAQ pages                                                                             | Common questions and answers                      |
| **Glossary**         | `Glossary.md`         | Living definitions                                                                                   | Governance terminology                            |
| **Roadmap**          | `Roadmap.md`          | Current status and roadmap                                                                           | What's happening now                              |

**Naming Convention**: Use `---` (triple dash) to create hierarchical page names:
- `Meeting-Notes---2025-IAC-Meetings---2025-11-06` simulates folder structure
- Alphabetically sorts pages by category
- Search-friendly

**Cross-Linking Strategy**:
- Wiki pages link to repo documents for canonical governance rules
- Repo documents link to Wiki for explanations and guides
- Meeting notes in Wiki link to GitHub PRs that implemented decisions

**Sidebar** (`_Sidebar.md`): Provides persistent navigation to all index pages

## Project Phases

### Phase 1: Governance Architecture Design
**Status**: Complete ✅

#### Completed Work
- [x] Document structure model decision (hierarchical with Colony Extensions)
- [x] ToIP Governance Metamodel alignment and mapping
- [x] Governance vs operational control boundaries defined (see [[OCME - When and What to Govern]])
- [x] Change management authority framework designed
- [x] Section 12 structure (Universal Controlled Docs + Colony Extensions registry)

#### Key Decisions
- **Hierarchical structure** using ToIP Extensions mechanism for scalability
- **Charter and GF separation** to maintain operational flexibility
- **Policy vs procedure distinction** to avoid over-governing operational documents
- **Colony autonomy** through independent Colony IACs managing colony-specific controlled documents

### Phase 2: Content Definition
**Status**: Complete ✅
**Started**: [[2025-11-28]]
**Completed**: [[2025-01-03]]

#### Objectives
Define what content belongs in each governance layer and who controls it.

#### Working Document
**OCME Governance Framework v1.0 DRAFT**: [[OCME_Governance_Framework_v1.0_DRAFT]]
- Complete ToIP 13-section skeleton created
- All Universal Controlled Documents mapped in Section 13.1
- All 3 Colony Extensions registered in Section 13.2
- Ready for iterative content development

#### Tasks
- [x] Create OCME Primary Document skeleton following ToIP 13-section structure (2025-11-28)
- [x] Define universal principles for OCME Primary Document Sections 1-11 ✅ 2026-01-03
  - What governance must apply to ALL colonies?
  - What values/principles are non-negotiable?
  - What organizational structures are universal?
- [x] Define delegation boundaries ✅ 2026-01-03
  - What can colonies customize?
  - What requires OCME IAC approval vs Colony IAC autonomy?
- [x] Create decision authority matrix
  - Map decisions to governing bodies (Board, OCME IAC, Colony IACs, ED, Working Groups)
  - Define escalation paths and dispute resolution
- [x] Draft colony acceptance criteria and onboarding process ✅ 2026-01-03
  - Technical requirements (platform, trust registry integration)
  - Governance requirements (IAC formation, alignment with OCME principles)
  - Resource requirements (management commitment, community building capacity)
- [x] Audit existing vault documents ✅ 2025-12-17
  - Identify which documents become Universal Controlled Documents
  - Identify which documents become Colony Controlled Documents
  - Identify which documents are operational (ED authority)
  - Identify gaps in current documentation
- [x] Define document type prefix system (e.g., GOV-, TECH-, CD-MV-) if using ✅ 2025-12-17
	- *CD for controlled document* 
- [x] Plan glossary expansion from current ~27 terms to ~60-80 terms ✅ 2025-12-17
  - Add colony governance terms (Orbital Colony, Colony IAC, Colony Extension, Master GF)
  - Add content management terms (Active/Inactive status, Archival License, Content DID)
  - Add revenue/business terms (Revenue Split, Treasury Allocation, Showrunner, Engagement Metrics)
  - Add cross-colony terms (Interoperability Standards, Universal Controlled Documents)
  - *I will just update the glossary as I build out the other documents*
- [x] Define review & amendment procedures for future CD-GOV-001 ✅ 2026-01-03

#### Key Deliverables
- Decision Authority Matrix
- Colony Acceptance Criteria Document
- Universal vs. Colony-Specific Governance Domain Map
- Vault Document Migration Plan

### Phase 3: Document Creation & Templates
**Status**: In Progress 🔄
**Started**: [[2025-01-03]]

#### Objectives
Create the actual governance documents and templates based on Phase 2 definitions.

#### Tasks

**OCME Primary Document**:
- [ ] Draft OCME Primary Document following ToIP 13-section structure
  - Section 1: Introduction
  - Section 2: Terminology and Notation
  - Section 3: Localization
  - Section 4: Governing Authority (Board, OCME IAC, ED)
  - Section 5: Administered by
  - Section 6: Purpose and Scope
  - Section 7: Objectives
  - Section 8: Principles
  - Section 9: General Requirements
  - Section 10: Revisions
  - Section 11: Extensions (how colonies extend the GF)
  - Section 12.1: Universal Controlled Documents
  - Section 12.2: Recognized Colony Extensions
  - Section 13: Glossary

**Colony Extension Template**:
- [ ] Create Colony Governance Extension Template
  - Template for Sections 1-11 (with inheritance references)
  - Template for Section 12 (colony controlled documents)
  - Guidance on what colonies must inherit vs. can customize
  - Sample controlled document examples

**Initial Colony Extensions**:
- [ ] Music Video Colony GF Extension
  - Migrate AIMVS-specific governance from current v0.3 GF
  - Add showrunner model
  - Define MV-specific controlled documents
- [ ] Gaming Colony GF Extension
  - Build from Gato partnership discussions
  - Define gaming-specific governance
  - Integrate Gato commercial agreement
- [ ] News Colony GF Extension
  - Build from Trust Source Media discussions
  - Define journalistic standards governance
  - Mariel's leadership structure

**Controlled Documents**:
- [ ] Convert existing policies to Universal Controlled Documents
- Payment Terms and Schedules
- Trust Registry Technical Specification
-  **Content Management Policy** (CD-002) - **NEW**
    - Defines content lifecycle (Active/Inactive states)
    - Establishes irrevocable archival licenses for existing curated collections
    - Registry permanence and DID retention requirements
    - Optional metadata removal for privacy (GDPR compliance)
    - Streamlined model: Active/Inactive toggle + optional privacy action
    - **Critical**: Formalizes rights asserted in recent OCME/AIMVS correspondence
    - **Status**: Draft v2.0 complete (2025-11-14)
    - **Location**: [[OCME Content Management Policy]]
- [[OCME Member Profile Management Policy]]
- Data Protection and Privacy Policy
- Dispute Resolution Framework
- Universal Legal Agreements Templates
- [ ] Create colony-specific controlled documents
  - Content definitions per colony
  - Quality standards per colony
  - Curator requirements per colony

**ToIP Compliance & Templates**:
- [ ] Add Section 10 (Revisions) to Primary Document template - ToIP compliance requirement
- [ ] Add Section 10 (Revisions) to all Controlled Document templates
- [ ] Define revision history table format (Version | Date | Description | Approved By)
- [ ] Plan RFC 2119 keyword strategy (content first, keywords during Phase 4 editing)
- [ ] Expand Appendix A glossary with colony-specific terms
- [ ] Create CD-GOV-001: Governance Framework Review and Amendment Procedures
  - Annual review cycle schedule and responsibilities
  - Amendment proposal process (build on [[OCME GF Update SOP]])
  - Voting requirements (simple majority vs supermajority, quorum rules)
  - Emergency amendment procedures
  - Public comment period duration and process
  - Effective date rules
  - Colony extension approval criteria

#### Key Deliverables
- OCME Primary Document (draft v1.0)
- Colony Extension Template
- 3 initial Colony Extensions (MV, Gaming, News)
- Universal Controlled Documents library
- Colony-specific Controlled Documents
- CD-GOV-001: Governance Framework Review and Amendment Procedures

### Phase 4: Migration & Integration
**Status**: Not Started

#### Objectives
Migrate the ~11-month gap of governance decisions into the formal framework and update GitHub repository.

#### Repository vs Wiki Structure Decision

**Main Repository = Canonical Governance Documents**
- **Purpose**: Official, normative governance framework
- **Contents**: Only what actually governs OCME
- **Think of it as**: The law library - only the actual laws, not the legislative history

```
Governance_Framework/
├── OCME_Primary_Document.md
├── controlled_documents/
│   └── [Official controlled docs]
├── colonies/
│   └── [Colony Extensions]
└── templates/
    └── [Official templates]
```

**Wiki = Context, Process, and History**
- **Purpose**: Help people understand and participate in governance
- **Contents**: Everything that supports/explains the GF

```
Wiki Structure:
├── Meeting Notes (IAC, Board, working groups)
├── Design Decisions (rationale for governance choices)
├── FAQs (common questions)
├── Guides (how to propose changes, start colonies, etc.)
├── Glossary (living definitions)
└── Progress & Roadmap
```

**Benefits**:
- Repository stays clean and focused on canonical governance
- Wiki provides rich context and learning materials
- Clear mental model: Repo = "What are the rules?", Wiki = "Why these rules? How do I use them?"
- Meeting notes show "how we got here" without cluttering the official framework

**Cross-Linking Strategy**:
- GF documents link to Wiki for guides and rationale
- Wiki pages link to specific GF sections for authoritative rules
- Meeting notes in Wiki link to PRs that implemented decisions

#### GitHub Repository Updates
- [ ] Update repository structure for new architecture
  - Root: OCME Primary Document
  - controlled_documents/: Universal controlled docs
  - colonies/: Colony Extensions
  - templates/: Official templates
  - Remove meetings/ folder (migrate to Wiki)
- [ ] Update Main_Document.md to generalize from AIMVS to broader OCME
- [ ] Integrate 2025 IAC decisions
  - Showrunner model (10% split)
  - Content management business rules
  - Payment policies
  - IAC structure updates
- [ ] Resolve Board vs. Governing Authority discrepancy
  - Update to reflect current board (Alan, Tommy, Darrell, possibly Elliott)
- [ ] Add colony governance model documentation
- [ ] Update Appendix F (IAC) with finalized membership criteria, voting rules
- [ ] Version bump to 1.0 for December 2025 release

**RFC 2119 Compliance**:
- [ ] Add RFC 2119 keywords (MUST/SHOULD/MAY in UPPERCASE) to all requirements
- [ ] Add RFC 2119 "Terminology and Notation" section to Primary Document
- [ ] Populate Section 10 revision history tables with historical decisions from [[2025 IAC Meeting Log]]

**File & Workflow Standards**:
- [ ] Define file naming conventions (format: YYYY-MM-DD_OCME-GF-v[X]_document-name_v[Y]_[status].pdf)
- [ ] Document GitHub collaborative governance workflow
  - How community proposes changes via Issues/PRs
  - Issue templates for governance proposals
  - GitHub Discussions for governance Q&A
  - PR labels for workflow (proposed → under-review → approved → published)

#### GitHub Wiki Setup
- [ ] Create Wiki structure (Meeting Notes, Design Decisions, FAQs, Guides, Glossary, Progress)
- [ ] Migrate meeting notes from vault to Wiki
  - 2025 IAC Meeting Log entries
  - 2024 IAC Meeting Log entries
  - Orbital Colonies meetings
  - Colony onboarding discussions
- [ ] Create Design Decisions pages
  - Why Hierarchical vs Flat Structure
  - Why Separate Charter and GF
  - Colony Extension Model Rationale
  - Policy vs Procedure Distinction
- [ ] Create initial Guides
  - How to Propose a Governance Change
  - How to Start a Colony
  - How to Read the GF
  - Understanding Controlled Documents
- [ ] Cross-link Wiki pages to repo documents and vice versa

#### Vault Documentation Updates
- [ ] Sync vault documents with GitHub or establish clear canonical source
- [ ] Update [[2024 Review of OCME Governance Framework]]
- [ ] Update [[Industry Advisory Council]] with membership criteria, terms
- [ ] Update [[OCME GF TLDR]] for colony model
- [ ] Update [[OCMEs Governance Framework Blog Post]]
- [ ] Finalize [[Draft criteria and process for Curator Membership]]
- [ ] Update [[OCME Executive Director Powers and Duties]]
- [ ] Clarify [[community_membership_agreement]] scope

#### Key Deliverables
- Updated GitHub repository with v1.0
- Synchronized vault documentation
- Migration of all 2025 IAC decisions into formal framework
- Updated public-facing explanations

### Phase 5: Communication & Rollout
**Status**: Not Started

#### Communication Channels
- [ ] Governance update notification system
- [ ] Member education/onboarding materials
- [ ] Change log/version control for governance docs
- [ ] Feedback mechanisms

#### Key Deliverables
- [ ] Governance update communication protocol
- [ ] Member notification templates
- [ ] Colony onboarding guide
- [ ] FAQ/explainer documents for new structure
- [ ] Ratification/consent mechanisms
- [ ] Public announcement of GF 1.0 release
- [ ] Colony-specific rollout plans (MV, Gaming, News)
- [ ] Member education webinars/resources

#### Communication Strategy
- Announce new federated structure to current members
- Explain how colony model affects them
- Walk through new governance document hierarchy
- Demonstrate how to navigate Primary Document vs Colony Extensions
- Provide clear escalation paths for questions/concerns

## Timeline
- **Phase 1**: 2025-11-07 to 2025-11-08 ✅ Complete
- **Phase 2**: 2025-11-28 to 2025-01-03 ✅ Complete
- **Phase 3**: 2025-01-03 🔄 In Progress
- **Phase 4**: Not yet scheduled
- **Phase 5**: Not yet scheduled
- **Target GF 1.0 Release**: December 2025 (per [[OCME Strategic Plan 2025]])

## Resources

### Official Governance Framework Repository
**GitHub**: https://github.com/Open-Commercial-Media-Ecosystem/Governance
- Current version: 0.3 (Dec 19, 2024)
- Structure: Main_Document.md + Appendices A-F
- Update process: GitHub issues → PRs → IAC vote → merge (per [[OCME GF Update SOP]])
- Status: No releases published yet (working toward 1.0)

### Key Governance Documents
**Core Framework**:
- [[2024 Review of OCME Governance Framework]]
- [[OCME GF Update SOP]]
- [[OCME GF TLDR]]
- [[Industry Advisory Council]]
- [[OCME Executive Director Powers and Duties]]

**Strategic**:
- [[OCME TELOS]]
- [[OCME Strategic Plan 2025]]

**Colony Model**:
- [[2025-11-03 Mariel Colony Onboarding]]
- [[2025-11-06 Orbital Colonies Meeting]]
- [[Ecosystem as Structure White Paper]]
- [[ECOSYSTEM - OCME Functional Spec]]

**Meeting Records**:
- [[2025 IAC Meeting Log]] (Primary source for decisions)
- [[2024 IAC Meeting Log]]

**Membership**:
- [[community_membership_agreement]]
- [[Draft criteria and process for Curator Membership]]
- [[OCME Content Creator License Agreement]]

**Public Communications**:
- [[OCMEs Governance Framework Blog Post]]
- [[Openness and Transparency at the OCME]]

### Stakeholders
- **OCME Board**: [[Alan Katzman]], [[Tommy Beringer]], [[Darrell O'Donnell]]
- **OCME IAC**: [[Tony Rose]], [[Laura Brugioni]], [[Papadu]], [[Braxton (Dez)]], [[Jaime Villagomez]]
- **Executive Director**: [[Andy Woodruff]]
- **Colony Leaders**: [[Mariel Meyers]] (Trust Source Media/News), [[Gato]] (Gaming), AIMVS Team (Music Video)
- **OCME Members**: Current and future

## Notes & Decisions
- Initial discovery triggered by need for governance clarity and scalability
- Focus on creating sustainable, decentralized governance model that empowers colonies
- **2025-11-10**: Content removal = termination interpretation clarified
  - **Context**: Member (Krista) requested full content removal; question arose whether this required separate membership termination
  - **Clarification**: Existing Content Creator License Agreement Section 11.1 & 11.3 already handle this scenario. Content removal request = termination; Section 11.3(a) automatically discontinues platform access/membership
  - **Result**: No new policy or amendment needed; existing terms are sufficient
  - **Source**: [[Krista - Content Termination Request]]
- **2025-11-14**: Content Management Policy proposed as Universal Controlled Document (CD-002)
  - **Context**: OCME/AIMVS correspondence asserted irrevocable archival licenses for existing curated collections, but these rights not formally documented in Governance Framework or Content Creator License Agreement
  - **Gap Identified**: Current GF (v0.3) and License Agreement do not address:
    - Content lifecycle states and management
    - Irrevocable vs. revocable licenses
    - What happens to curated collections when creators deactivate content
    - Registry permanence and DID retention policies
    - Post-termination archival rights
  - **Solution**: Created streamlined Content Management Policy (v2.0) establishing:
    - Simple two-state model (Active/Inactive) aligned with ContentDIDDocument schema
    - Irrevocable archival licenses for content incorporated into collections before status change
    - Registry permanence (Content DIDs never deleted, only status changes)
    - Optional metadata removal for GDPR compliance when inactive
    - Curator-friendly approach (existing playlists/shows always work)
  - **Status**: Draft v2.0 complete; proposed for Phase 3 integration as CD-002
  - **Priority**: CRITICAL - Formalizes legal position taken in recent correspondence
  - **Location**: `03_Archives/OCME Edit Deactivate and Delete Content Policy.md`
- **2025-11-17**: Governance formatting research completed; key architectural decisions validated
  - Research validated Phase 1 hierarchical structure decision
  - Key decisions made:
    1. **No data duplication** - Parameters exist in ONE place only
    2. **GitHub as canonical source** - Issues, PRs, Discussions handle community participation
    3. **Content first, compliance second** - Draft content clearly, add RFC 2119 keywords during editing
    4. **Build on existing glossary** - Expand Appendix A rather than starting over
    5. **GitHub version control > separate living versions** - Git provides full history, diff, and transparency

### Rejected Approaches (Document Rationale)
- ❌ **YAML frontmatter / MRG duplication** - Creates sync problems, not how vLEI actually works, duplicates data between frontmatter and document body
- ❌ **Separate "living Google Docs"** - GitHub Issues/PRs/Discussions provide superior collaboration with full version history
- ❌ **200+ term glossary** - Overkill for OCME's scale; 60-80 terms more appropriate for ecosystem of ecosystems model

### Future Investigation Items
- 🔍 What vLEI actually does for machine-readable governance (separate schema files + cryptographic binding via SAID)
- 🔍 Whether OCME needs machine-readable parameters at all (do operational systems extract rules automatically, or do humans implement governance decisions in code?)
- 🔍 If needed: Follow vLEI model with separate schema files, not embedded frontmatter
