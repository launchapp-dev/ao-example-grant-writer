# Grant Writer — Agent Context

This project is an autonomous grant proposal pipeline for nonprofit organizations.
It uses multiple specialized AI agents to research funders, draft proposals, build budgets,
and compile submission-ready grant packages.

## What This Project Does

The pipeline takes an organization profile and a list of funding sources, then:
1. Scans for matching grant opportunities using web search
2. Checks eligibility and selects the best opportunity
3. Researches the funder's priorities and past grants
4. Drafts a complete proposal narrative tailored to the funder
5. Builds a detailed line-item budget with justifications
6. Runs peer review with a rework loop (max 2 revisions)
7. Pauses for executive sign-off (manual gate)
8. Compiles the full submission package

## Working Directory Layout

```
grant-writer/
├── config/
│   ├── org-profile.yaml        ← Edit this with real org data before running
│   └── funding-sources.yaml    ← Add/remove funders as needed
├── templates/
│   └── proposal-template.md    ← Proposal structure guidance for the writer agent
├── input/
│   └── sample-rfp.md           ← Optional: specific RFP documents to respond to
├── workspace/                   ← Created during run — do not hand-edit
│   ├── opportunities.json       ← Output of scan-opportunities phase
│   ├── eligibility-report.json ← Output of check-eligibility phase
│   ├── funder-brief.json       ← Output of funder-research phase
│   ├── proposal-draft.md       ← Output of draft-proposal phase
│   ├── budget.json             ← Output of build-budget phase
│   ├── budget-narrative.md     ← Output of build-budget phase
│   └── review-feedback.json    ← Output of peer-review phase
└── output/                      ← Final submission package
    ├── cover-letter.md
    ├── proposal-final.md
    ├── budget-final.json
    ├── budget-narrative-final.md
    ├── org-capacity-statement.md
    └── MANIFEST.md
```

## Configuring for a Real Organization

1. **Edit `config/org-profile.yaml`**: Replace all placeholder data with your organization's actual information.
   Critical fields: mission, target_populations, programs (with real outcome data), financials (especially indirect_cost_rate), track_record.

2. **Edit `config/funding-sources.yaml`**: Add foundations and government programs relevant to your work and geography.
   Remove irrelevant entries. Mark foundations where you have existing relationships.

3. **Optional — Add specific RFPs**: If responding to a known open RFP, add the full text to `input/`.
   The opportunity-scanner will find it and the eligibility-checker will prioritize it.

## Running the Pipeline

```bash
# Full grant proposal pipeline (default)
ao daemon start

# Quick opportunity scan only
ao run quick-scan

# Resume from proposal writing (eligibility already confirmed)
ao run proposal-only
```

## Workspace Files

The `workspace/` directory is created and managed by the workflow — agents write intermediate
artifacts here as they complete each phase. Do not manually edit workspace files unless you
are intentionally intervening in a paused or failed run.

If you need to restart from a specific phase, you can delete workspace files for that phase
and subsequent phases, then resume.

## Manual Gate

The pipeline pauses at the `executive-approval` phase for a human to review the complete
proposal and budget before final packaging. Use the AO daemon UI or CLI to approve, rework,
or skip at this point.

## Output Files

The final submission package in `output/` is ready for submission. Review `output/MANIFEST.md`
for the complete checklist including required attachments (IRS letter, audited financials, etc.)
that must be gathered manually before submitting.

## Agent Models

| Agent | Model | Why |
|-------|-------|-----|
| opportunity-scanner | claude-haiku-4-5 | Fast, structured data extraction |
| eligibility-checker | claude-haiku-4-5 | Systematic rule matching, no creativity needed |
| funder-researcher | claude-sonnet-4-6 | Nuanced synthesis of complex information |
| proposal-writer | claude-opus-4-6 | Creative, persuasive narrative writing is the bottleneck |
| budget-analyst | claude-sonnet-4-6 | Financial reasoning and narrative justification |
| peer-reviewer | claude-sonnet-4-6 | Rigorous evaluation against multiple criteria |
| package-assembler | claude-haiku-4-5 | Structured assembly and formatting |

## AO Features Demonstrated

- **Multi-agent pipeline**: 7 specialized agents with distinct models and roles
- **Decision contracts**: Eligibility verdict routing, review verdict routing
- **Rework loops**: Peer review failure triggers return to draft-proposal (max 2 cycles)
- **Manual approval gate**: Executive sign-off before final packaging
- **Output contracts**: Structured JSON for intermediate artifacts
- **Multi-model routing**: Haiku/Sonnet/Opus assigned by task type
- **Command phases**: Validation and manifest generation in finalize phase
- **Multiple workflows**: grant-proposal (full), quick-scan, proposal-only

## Notes for Agents

- Always read `config/org-profile.yaml` before generating any content — all claims about
  the organization must be grounded in this file
- Do not invent statistics, outcomes, or capabilities not present in org-profile.yaml
- `workspace/review-feedback.json` must be read by the proposal-writer if it exists —
  revisions must explicitly address every `required_revisions` item
- Budget numbers must be internally consistent with the personnel described in the proposal narrative
- The cover letter must be addressed to the specific program officer named in funder-brief.json
