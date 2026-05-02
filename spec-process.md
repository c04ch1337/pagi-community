# PAGI specification process

This document summarizes how proposals become PAG documents. The site’s **Submit** page mirrors this for contributors.

## States

| State | Meaning |
|-------|---------|
| **DRAFT** | Author-led revision; community feedback; expires after **6 months** without activity unless renewed. |
| **PROPOSED** | Ready for formal review; **minimum 30 days**; blocking concerns must be resolved; maintainer vote (simple majority to advance toward FINAL unless governance says otherwise). |
| **FINAL** | Immutable published specification; permanent PAG number; changes only via successor spec or errata. |
| **EXPERIMENTAL** | Novel or PoC; not recommended for production; may never reach FINAL. |
| **OBSOLETE / SUPERSEDED** | Replaced; successor PAG referenced; archive kept. |

## How to submit

### 1. Start a discussion

- Email **proposals@pagi.community** with subject `[PRE-DRAFT] Your Idea Here`.
- Allow at least **2 weeks** of discussion before a formal draft PR where practical.

### 2. Write an Internet-Draft-style document

Use Markdown or plain text. Recommended sections:

- Abstract  
- Introduction (problem statement)  
- Requirements / design goals  
- Technical specification  
- Implementation considerations  
- Security and privacy implications  
- References and dependencies on other PAGs  
- Authors and contributors  

File name: `pagi-draft-<topic>-<version>.md` (e.g. `pagi-draft-mesh-discovery-01.md`).

### 3. Open a pull request

- Add the draft under `specs/drafts/`.
- Request review from maintainers / nominated reviewers.
- Iterate on feedback; bump version (`01` → `02`) for substantial revisions.

### 4. DRAFT phase

- Minimum **4 weeks** of community feedback on typical drafts (adjust for complexity).
- Discussion primarily on the PR; mailing lists optional per the [Community](https://pagi.community/community/) page when the site is live.

### 5. Advance to PROPOSED

- Author or sponsor requests advancement on the proposals list with evidence of addressed feedback and implementation interest where relevant.
- Maintainers may schedule a consensus call.

### 6. PROPOSED review

- **30+ days** active review.
- Editors integrate editorial feedback; technical blocking issues must be closed.

### 7. FINAL

- Final **10-day** call window can be used before assignment of a PAG number (exact voting thresholds are defined in [GOVERNANCE.md](./GOVERNANCE.md)).
- On acceptance: document moves to `specs/final/` with stable identifier (e.g. `pagi-001-*.md`).

## Errata

Corrections to **FINAL** specs are filed under `specs/errata/` as separate documents. The finalized spec file is not edited for substantive fixes.

## Roles

- **Authors:** write and revise drafts.  
- **Community reviewers:** voluntary technical review in public.  
- **Maintainers:** lifecycle decisions, merge approval, advancement votes.  
- **Editors:** consistency, formatting, cross-references.  
- **Errata editor:** tracks published corrections.  

## Categories

CORE, MESH, COMPUTE, SECURITY, TOKENOMICS, GOVERNANCE, INFORMATIONAL — see the website **Specifications** section for descriptions.
