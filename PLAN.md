# Grant Writer — Example Plan

## Overview

A grant proposal pipeline for nonprofit organizations. Scans funding opportunities, checks eligibility, researches funder priorities, drafts proposal narratives, builds budgets, runs peer review, and compiles submission packages. Demonstrates web search MCP, multi-agent pipeline, phase routing with rework loops, manual approval gates, and decision contracts.

## Agent Roles

| Agent | Model | Role |
|---|---|---|
| **opportunity-scanner** | claude-haiku-4-5 | Scans funding databases and extracts structured opportunity data |
| **eligibility-checker** | claude-haiku-4-5 | Checks org profile against funder requirements; issues eligible/ineligible verdict |
| **funder-researcher** | claude-sonnet-4-6 | Deep-dives into funder priorities, past grants, strategic alignment |
| **proposal-writer** | claude-opus-4-6 | Drafts the full proposal narrative (need statement, methodology, evaluation plan) |
| **budget-analyst** | claude-sonnet-4-6 | Builds detailed line-item budget with justifications |
| **peer-reviewer** | claude-sonnet-4-6 | Reviews proposal for quality, coherence, compliance; issues pass/revise verdict |
| **package-assembler** | claude-haiku-4-5 | Compiles all components into final submission package |

## Phase Pipeline

```
scan-opportunities
    → check-eligibility
        → eligibility-decision (eligible → funder-research, ineligible → stop)
            → funder-research
                → draft-proposal
                    → build-budget
                        → peer-review
                            → review-decision (pass → executive-approval, revise → draft-proposal)
                                → executive-approval (manual gate: approve/rework/skip)
                                    → compile-package
                                        → finalize (command phase)
```

### Phase Details

1. **scan-opportunities** (agent: opportunity-scanner)
   - Reads `config/org-profile.yaml` for org mission, focus areas, budget range
   - Reads `config/funding-sources.yaml` for known funding databases/URLs
   - Uses web search to find matching grant opportunities
   - Outputs `workspace/opportunities.json` — array of opportunities with deadlines, amounts, requirements

2. **check-eligibility** (agent: eligibility-checker)
   - Reads `workspace/opportunities.json` and `config/org-profile.yaml`
   - For each opportunity: checks org type match, geographic eligibility, budget fit, focus area alignment
   - Scores eligibility and selects best-fit opportunity
   - Issues verdict: `eligible` (found match) or `ineligible` (no viable opportunities)
   - Outputs `workspace/eligibility-report.json` with selected opportunity and reasoning

3. **eligibility-decision** (decision phase)
   - Routes based on eligibility-checker verdict
   - `eligible` → funder-research
   - `ineligible` → null (abort with explanation)

4. **funder-research** (agent: funder-researcher)
   - Reads selected opportunity from `workspace/eligibility-report.json`
   - Uses web search to research funder: past grants awarded, strategic priorities, review criteria
   - Uses sequential thinking to map org strengths to funder priorities
   - Outputs `workspace/funder-brief.json` — priorities, past grants, alignment analysis, writing strategy

5. **draft-proposal** (agent: proposal-writer)
   - Reads all workspace artifacts + `templates/proposal-template.md`
   - Drafts complete proposal narrative:
     - Executive summary
     - Statement of need (with data/citations)
     - Project description / methodology
     - Goals, objectives, measurable outcomes
     - Organizational capacity / track record
     - Evaluation plan
     - Sustainability plan
   - Outputs `workspace/proposal-draft.md`

6. **build-budget** (agent: budget-analyst)
   - Reads `workspace/proposal-draft.md` and `config/org-profile.yaml`
   - Builds line-item budget: personnel, fringe, supplies, travel, contractual, other, indirect
   - Each line item gets a narrative justification
   - Calculates totals, matches to funder limits
   - Outputs `workspace/budget.json` and `workspace/budget-narrative.md`

7. **peer-review** (agent: peer-reviewer)
   - Reads proposal draft, budget, funder brief, eligibility report
   - Evaluates against standard grant review criteria:
     - Clarity and persuasiveness of need statement
     - Feasibility of methodology
     - Measurability of outcomes
     - Budget reasonableness and justification
     - Alignment with funder priorities
     - Completeness of required sections
   - Issues verdict: `pass` or `revise` with specific feedback
   - Outputs `workspace/review-feedback.json`

8. **review-decision** (decision phase)
   - Routes based on peer-reviewer verdict
   - `pass` → executive-approval
   - `revise` → draft-proposal (rework loop, max 2 attempts)

9. **executive-approval** (manual gate)
   - Pauses for human review of complete proposal + budget
   - Options: `approve` (proceed), `rework` (back to draft-proposal), `skip` (abort)

10. **compile-package** (agent: package-assembler)
    - Reads all workspace artifacts
    - Compiles final submission package: cover letter, proposal, budget + narrative, org capacity statement
    - Outputs to `output/` directory

11. **finalize** (command phase)
    - Copies key artifacts to `output/`
    - Generates `output/MANIFEST.md`
    - Lists deliverables

## Workflows

### grant-proposal (default)
Full pipeline: scan → eligibility → research → write → budget → review → approve → package

### quick-scan
Abbreviated: scan → eligibility check only. Use to identify opportunities before committing to a full proposal.

## MCP Servers

| Server | Purpose |
|---|---|
| **filesystem** | Read config, write workspace/output artifacts |
| **sequential-thinking** | Structured reasoning for funder alignment analysis and proposal strategy |

Note: Web search is referenced in agent directives but configured at the AO daemon level, not per-project.

## Directory Structure

```
grant-writer/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   └── mcp-servers.yaml
├── config/
│   ├── org-profile.yaml         # Organization profile and capabilities
│   └── funding-sources.yaml     # Known funding databases and opportunity sources
├── templates/
│   └── proposal-template.md     # Proposal narrative structure template
├── input/                       # Optional: specific RFP documents to respond to
│   └── sample-rfp.md
├── workspace/                   # Created by workflow — intermediate artifacts
│   ├── opportunities.json
│   ├── eligibility-report.json
│   ├── funder-brief.json
│   ├── proposal-draft.md
│   ├── budget.json
│   ├── budget-narrative.md
│   └── review-feedback.json
├── output/                      # Final deliverables
│   ├── cover-letter.md
│   ├── proposal-final.md
│   ├── budget-final.json
│   ├── budget-narrative-final.md
│   └── MANIFEST.md
├── CLAUDE.md
└── README.md
```

## AO Features Demonstrated

- **Multi-agent pipeline**: 7 specialized agents with distinct models and roles
- **Decision contracts**: Eligibility verdict (eligible/ineligible), review verdict (pass/revise)
- **Phase routing**: Rework loop on review failure (max 2 rework attempts)
- **Manual approval gate**: Executive sign-off before final packaging
- **Web search MCP**: Opportunity scanning and funder research
- **Sequential thinking MCP**: Strategic alignment analysis
- **Command phases**: Final package assembly
- **Output contracts**: Structured JSON for opportunities, eligibility, budget, review feedback
- **Multi-model routing**: Haiku for fast parsing, Sonnet for analysis, Opus for creative writing

## Key Design Decisions

1. **Opus for proposal writing**: Grant narratives require persuasive, nuanced writing — this is the creative bottleneck and justifies the strongest model.
2. **Haiku for scanning and assembly**: These are structured data extraction/compilation tasks — fast and cheap is better.
3. **Rework loop on peer review**: Real grant writing always involves revision. Max 2 rework cycles prevents infinite loops.
4. **Manual gate before packaging**: Humans must sign off before a grant proposal goes out the door.
5. **Eligibility check as early gate**: No point researching funders or writing proposals for opportunities the org doesn't qualify for.
6. **Separate budget agent**: Budget construction is a specialized skill distinct from narrative writing — keeping them separate produces better results.
