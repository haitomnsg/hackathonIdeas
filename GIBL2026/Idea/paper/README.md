# Sahayak Paper — Working Drafts

Draft v1 of the GIBL 2026 Hackathon Track C submission: *Sahayak: A Telephony-Native Multi-Agent Voice Banking Assistant for NepGlish Speakers*.

**Submission deadline:** 2026-05-04, 5:00 PM NST.

## Sections (in paper order)

| # | Section | File | Approx. words |
|---|---|---|---|
| 1 | Cover Letter | [sections/01_cover_letter.md](sections/01_cover_letter.md) | ~700 |
| 2 | Title Page | [sections/02_title_page.md](sections/02_title_page.md) | — |
| 3 | Abstract | [sections/03_abstract.md](sections/03_abstract.md) | ~430 |
| 4 | Problem Description | [sections/04_problem_description.md](sections/04_problem_description.md) | ~1,400 |
| 5 | Related Works | [sections/05_related_works.md](sections/05_related_works.md) | ~1,600 |
| 6 | Proposed Methodology | [sections/06_proposed_methodology.md](sections/06_proposed_methodology.md) | ~2,300 |
| 7 | Implementation Mechanism | [sections/07_implementation_mechanism.md](sections/07_implementation_mechanism.md) | ~2,800 |
| 8 | Future Possible Improvements | [sections/08_future_improvements.md](sections/08_future_improvements.md) | ~1,100 |
| 9 | References | [sections/09_references.md](sections/09_references.md) | 40 entries (prune to 25–35) |

**Running total body text:** ~10,300 words across Sections 3–8.

## Figures

| # | Figure | File |
|---|---|---|
| F1 | High-level System Architecture | [figures/F1_system_architecture.md](figures/F1_system_architecture.md) |
| F2 | Agent Pipeline (per-turn) | [figures/F2_agent_pipeline.md](figures/F2_agent_pipeline.md) |
| F3 | Telephony Stack | [figures/F3_telephony_stack.md](figures/F3_telephony_stack.md) |
| F4 | NepGlish Processing Flow | [figures/F4_nepglish_processing.md](figures/F4_nepglish_processing.md) |
| F5 | NBIC Corpus Construction | [figures/F5_nbic_construction.md](figures/F5_nbic_construction.md) |
| F6 | End-to-End Call Sequence | [figures/F6_call_sequence.md](figures/F6_call_sequence.md) |
| F7 | Authentication State Machine | [figures/F7_auth_state_machine.md](figures/F7_auth_state_machine.md) |
| F8 | Duress Pipeline + Silent-Alert Flow | [figures/F8_duress_pipeline.md](figures/F8_duress_pipeline.md) |
| F9 | Deployment Topology | [figures/F9_deployment_topology.md](figures/F9_deployment_topology.md) |

## Tables

| # | Table | Location |
|---|---|---|
| T1 | Coverage matrix of existing voice-banking approaches | Inline in §4.5 |
| T2 | Related-works gap analysis | Inline in §5.7 |
| T3 | NBIC composition plan | [figures/tables.md](figures/tables.md) |
| T4 | Evaluation metrics and target SLAs | [figures/tables.md](figures/tables.md) |
| T5 | Failure modes and graceful degradation | Inline in §7.6 |

## Master outline

See [outlines/00_master_outline.md](outlines/00_master_outline.md) for the full section-by-section map and figure inventory.

## Outstanding pre-submission work

1. **Fill placeholders.** Every `[TEAM_MEMBER_*]`, `[DATE]`, `[email]` in §§1–2.
2. **References pass.** Sweep all `[CITE: ...]` markers in §§4–8, match each to a numbered entry in §9, verify bibliographic detail. Convert bibliography to the committee's required style once known. Prune from ~40 to 25–35 actually-cited entries.
3. **Nepal-specific sources.** The 📋-marked entries in §9 (NRB, NTA, CBS, Cyber Bureau, GIBL annual report) are non-negotiable — locate, read, and cite precisely.
4. **Render mermaid.** Every figure file is publication-ready markdown + mermaid; export to PNG/SVG for the final PDF using a consistent theme.
5. **Formatting/compilation.** Assemble into the committee's required format (Word / LaTeX / PDF). Check word count against any limit the submission form imposes.
6. **Internal review.** At least one team member reads the paper end-to-end for narrative consistency and tone, one for technical precision, one for proof-reading.
7. **Submit well before 2026-05-04 17:00 NST** — do not leave to the last hour.
