# Review and Amendment Guidelines 
## Overview

This document consolidates how governance documents are reviewed, proposed, and amended within the OCME ecosystem. It serves as a design decision reference that will inform the formal Controlled Document.

## Change Authority by Document Layer

| Document Layer                     | Change Authority                             | Voting Requirement |
| ---------------------------------- | -------------------------------------------- | ------------------ |
| **OCME Charter**                   | Board + State Filing                         | Board vote         |
| **Primary GF (Sections 1-13)**     | OCME IAC + Board Approval                    | Supermajority      |
| **Universal Controlled Documents** | OCME IAC                                     | Simple Majority    |
| **Colony Extensions**              | Colony IAC (with OCME IAC compliance review) | Per colony rules   |
| **Operational Documents**          | Executive Director                           | ED discretion      |

## Proposal Process

All governance framework updates follow this workflow:

```
GitHub Issue → ED Review → Draft in Branch → Pull Request → IAC Discussion → Vote
```

### Step-by-Step

1. **GitHub Issue Created**
   - Anyone can propose a governance change via GitHub issue
   - Issue should describe the change and rationale

2. **Executive Director Acknowledges**
   - ED reviews the proposal for validity
   - ED may deny proposals that are out of scope or procedurally invalid

3. **Governance Document Updates Drafted**
   - If approved, changes are drafted in a feature branch
   - Drafts should follow existing document conventions

4. **Pull Request Created**
   - PR links back to the original issue
   - Creates transparent record of proposed changes

5. **IAC Discussion**
   - Proposal discussed at IAC meeting
   - Questions addressed, feedback incorporated
   - Best faith effort to reach consensus before calling a vote

6. **Vote Called**
   - If consensus not reached, formal vote is called
   - Vote held at next meeting where quorum is met (allows time for questions)

7. **Outcome**
   - If voting requirements met → Governance update approved, PR merged
   - If not met → Governance update rejected

## Voting Rules

### Consensus First

The IAC should make a best faith effort to reach consensus and avoid a vote altogether. Voting is a fallback when consensus cannot be achieved.

### Voting Thresholds

| Document Type | Threshold Required |
|---------------|-------------------|
| **Main Document (Primary GF)** | Supermajority: 66.66% quorum, 66.66% vote to pass |
| **Controlled Documents (Appendices)** | Simple Majority: 51% quorum, majority vote to pass |

### Voting Requirements

- **Quorum required**: IAC members can only vote in meetings with quorum
- **3 days' notice**: Voting items must be announced with at least 3 days' notice
- **Time rule**: After discussion, vote held at next meeting where quorum is met

### IAC Chair Responsibilities

- Organizing meetings and communication channels
- Checking quorum before votes
- Administering votes and recording outcomes
- Maintaining updated membership list

## Colony Extension Amendments

Colony-specific governance follows a similar process within the Colony IAC:

1. Proposal made to Colony IAC
2. Discussion and consensus attempt
3. Colony IAC vote (per colony-specific rules)
4. OCME IAC compliance review (ensures alignment with universal principles)

Colonies cannot amend universal governance - only their colony-specific controlled documents.

## Future Formalization (CD-GOV-001)

This design decision will be formalized as CD-GOV-001 in Phase 3, adding:

- Annual review cycle schedule and responsibilities
- Emergency amendment procedures
- Public comment period duration and process
- Effective date rules
- Colony extension approval criteria
