# CostQueryPro — Project Provenance and Development History

| Record | Details |
|---|---|
| Project | CostQueryPro (CQP) |
| Original developer | Brice A. Nelson |
| Record established | November 26, 2026 |
| License | MIT, established in 2025 |
| Domain | costquerypro.com |
| Original domain purchase | November 7, 2025 |
| Status | Independent development paused following corporate adoption |

## 1. Purpose

This document records the origin, independent development history, licensing, corporate adoption, and intended future direction of CostQueryPro. It establishes a historical baseline for distinguishing the original project from subsequent independently maintained implementations.

This is a retrospective record prepared on November 26, 2026. It supplements, rather than replaces, contemporaneous Git history, publications, licensing records, and domain registration records. It is not a legal determination of ownership.

## 2. Project origin

CostQueryPro originated as a personally initiated software project intended to address construction cost information retrieval and analytics in municipal infrastructure engineering.

The original developer presented the concept to McKim & Creed (MC), with the objective of potentially leading a team to develop the application. The proposed initiative did not proceed at that time. Development of CostQueryPro was not assigned as an employment responsibility.

Following that initial presentation, the developer continued pursuing the project independently.

## 3. Independent development

The original application was developed over approximately two years, primarily during nights and weekends, using personal computing equipment and development tools.

The project was not a separately compensated development assignment. The developer's work computer did not have Python or a code editor available for this development. No MC datasets had been incorporated into the original application at the time of handoff.

The development history is documented through Git commits, personal blog publications, and LinkedIn posts. Exact dates and references should be recorded in the evidence register below.

## 4. Licensing and domain registration

CostQueryPro was released under the MIT license in 2025, before MC began its subsequent development activities in 2026. The original license and copyright notice are retained in the repository history.

The domain `costquerypro.com` was originally purchased on November 7, 2025, before MC reviewed the GitHub repository. The domain was acquired for the independent project.

The MIT license permits use, modification, and redistribution subject to its notice requirements. The license does not itself constitute a transfer of copyright ownership or require recipients to return subsequent modifications.

## 5. Corporate adoption in 2026

Following the hiring of an AI development lead at MC, the original developer provided the CostQueryPro GitHub repository to that individual for review and subsequent development.

The developer reports that McKim & Creed’s AI development lead assessed CostQueryPro as approximately 70–75% complete at the time of handoff. This assessment was provided by the AI development lead, not by the original developer. The assessment methodology and any contemporaneous written record have not yet been verified; the percentage does not establish production readiness.

No formal project-specific ownership transfer agreement has been identified by the developer. The precise repository acquisition method is not confirmed. No GitHub fork has been observed by the developer; a clone or other repository copy may have been used.

MC subsequently continued development in a separate implementation, known internally as Cost Monkey, and incorporated corporate data. As of November 26, 2026, the developer understands that implementation to be in beta. The developer has not reviewed or had access to its subsequent source code and makes no claims regarding its architecture, implementation details, or exact relationship to the original code.

## 6. Pre-adoption baseline

The baseline represents the last verified independently developed repository revision preceding the provision of the repository to MC. It does not establish the exact revision copied by MC unless separately confirmed.

| Baseline attribute | Value |
|---|---|
| Repository URL | TBD — verify |
| Branch | TBD — verify |
| Full commit SHA | TBD — verify |
| Commit date | TBD — verify |
| Repository handoff date | TBD — verify |
| Proposed annotated tag | `pre-adoption-2026` |
| Estimated scope completion | 70–75% (assessment attributed to MC’s AI development lead) |
| Corporate data incorporated | None, according to developer recollection |
| Production readiness | Not established |

### 6.1 Baseline technical inventory

Populate this section from the verified historical revision, not from the current corporate implementation.

| Area | Historical implementation status | Supporting file or commit |
|---|---|---|
| Backend | TBD | TBD |
| Frontend | TBD | TBD |
| Database and schema | TBD | TBD |
| Cost query functionality | TBD | TBD |
| Analytics | TBD | TBD |
| Tests and verification | TBD | TBD |
| Documentation | TBD | TBD |
| Deployment readiness | TBD | TBD |

## 7. Development lineage

```text
Original CostQueryPro (independent development)
    |
    +-- MIT license established in 2025
    +-- Domain purchased November 7, 2025
    |
    +-- Repository provided to MC in 2026
    |       |
    |       +-- Cost Monkey (separately maintained corporate implementation)
    |           Corporate data and subsequent development
    |
    +-- CostQueryPro (potential independent continuation)
        Original repository history and future personal development
```

The diagram represents the known project history conceptually; it is not a verified Git commit graph or determination of legal rights.

## 8. Future independent development

The intended next phase is a noncommercial portfolio-oriented modernization of CostQueryPro, following completion of Voyager Tracker as a full-stack learning project.

The proposed architecture includes:

- Python and FastAPI backend, hosted on Render or Heroku.
- Next.js and TypeScript frontend, hosted on Vercel.
- PostgreSQL database, potentially hosted on Render.
- Publicly sourced or synthetic construction cost datasets with documented provenance and usage rights.
- Statistical cost analysis and potential probabilistic estimating and capital budget risk analysis.

These are proposed future capabilities, not claims about the historical implementation. Future development will maintain separation from corporate source code, confidential information, and proprietary datasets, and will be subject to applicable employment obligations and intellectual property rights. Commercialization is not part of the current scope.

## 9. Evidence register

Maintain supporting records privately where they contain personal, confidential, or internal information. Do not commit internal correspondence or receipts containing sensitive details to a public repository.

| ID | Evidence | Date or reference | Status |
|---|---|---|---|
| E-01 | Original repository and earliest development commits | TBD | Verify |
| E-02 | Commit introducing MIT license | 2025; SHA TBD | Verify |
| E-03 | Original domain purchase receipt | 2025-11-07 | Developer reported; preserve receipt |
| E-04 | Blog publications documenting development | TBD | Collect links |
| E-05 | LinkedIn publications documenting development | TBD | Collect links |
| E-06 | Original concept presentation | TBD | Preserve authorized records |
| E-07 | Repository handoff correspondence | 2026; exact date TBD | Preserve authorized records |
| E-08 | Last verified pre-adoption revision | SHA TBD | Verify and tag |
| E-09 | Historical scope and checklist | TBD | Provide historical scope context for the AI development lead’s assessment |

## 10. Baseline verification checklist

- [ ] Verify the repository handoff date.
- [ ] Identify the last independently developed revision before handoff.
- [ ] Record its full commit SHA, branch, and date.
- [ ] Verify the original MIT license commit and copyright notice.
- [ ] Preserve the original domain purchase receipt.
- [ ] Record dated public blog and LinkedIn references.
- [ ] Complete the historical technical inventory from the baseline revision.
- [ ] Record the date and context of the AI development lead’s 70–75% assessment and preserve any authorized supporting documentation, if available.
- [ ] Create an annotated Git tag pointing to the verified historical revision.
- [ ] Review the document for confidential or nonpublic corporate information before publishing.
- [ ] Review applicable employment and intellectual property provisions before resuming or publicly relaunching development.
- [ ] Commit the retrospective provenance record without rewriting or backdating historical commits.

## 11. Record maintenance

Future revisions should distinguish verified facts, developer recollections, estimates, and proposed development. Corrections should be recorded transparently through normal Git commits. The original historical baseline tag should remain unchanged once verified.
