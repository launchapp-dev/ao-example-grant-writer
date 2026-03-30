# Grant Proposal Pipeline

Autonomous grant writing pipeline for nonprofits — scans funding opportunities, checks eligibility, researches funders, drafts proposals, builds budgets, runs peer review, and compiles submission-ready packages.

## Workflow Diagram

```
                    ┌─────────────────────┐
                    │  scan-opportunities  │  opportunity-scanner (Haiku)
                    │  Web search for      │  Reads org profile + funding sources
                    │  matching grants     │  Outputs opportunities.json
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  check-eligibility   │  eligibility-checker (Haiku)
                    │  Score & rank each   │  Outputs eligibility-report.json
                    │  opportunity         │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │  eligibility-decision│  Decision phase
                    └─────┬──────────┬────┘
                 eligible │          │ ineligible
                          │          ▼
                          │        STOP (no viable opportunities)
                          │
                ┌─────────▼─────────┐
                │   funder-research  │  funder-researcher (Sonnet)
                │  Priorities, past  │  Outputs funder-brief.json
                │  grants, strategy  │
                └─────────┬─────────┘
                          │
           ┌──────────────▼──────────────┐◄─────────────────────────┐
           │       draft-proposal         │  proposal-writer (Opus)  │
           │  Full narrative with need,   │  Reads funder brief +    │ rework
           │  methodology, outcomes, eval │  review feedback if any  │ loop
           └──────────────┬──────────────┘                          │
                          │                                          │
                ┌─────────▼─────────┐                              │
                │    build-budget    │  budget-analyst (Sonnet)     │
                │  Line-item budget  │  Outputs budget.json +       │
                │  with justification│  budget-narrative.md         │
                └─────────┬─────────┘                              │
                          │                                          │
                ┌─────────▼─────────┐                              │
                │    peer-review     │  peer-reviewer (Sonnet)      │
                │  Score against 10  │  Outputs review-feedback.json│
                │  criteria (1-5)    │                              │
                └─────────┬─────────┘                              │
                          │                                          │
                ┌─────────▼─────────┐                              │
                │  review-decision   │  Decision phase              │
                └─────┬─────────┬───┘                              │
              pass    │         │ revise ──────────────────────────┘
                      │         │         (max 2 rework cycles)
             ┌────────▼──────┐
             │executive-     │  MANUAL GATE
             │approval       │  Human reviews proposal + budget
             └──┬─────┬──────┘
         approve│     │rework ──────────► back to draft-proposal
                │     │skip ────────────► STOP
     ┌──────────▼──┐
     │compile-     │  package-assembler (Haiku)
     │package      │  Cover letter, final proposal, budget,
     └──────┬──────┘  org capacity statement, MANIFEST
            │
     ┌──────▼──────┐
     │  finalize   │  Command phase — validate output files
     └─────────────┘  Print submission checklist
```

## Quick Start

```bash
# 1. Configure your organization
edit config/org-profile.yaml      # Replace with real org data
edit config/funding-sources.yaml  # Add relevant funders

# 2. Run the full pipeline
cd examples/grant-writer
ao daemon start

# 3. Wait for executive-approval gate, then approve via AO UI/CLI

# 4. Review your submission package
cat output/MANIFEST.md
```

### Alternate Workflows

```bash
# Just scan for opportunities (no full proposal)
ao run quick-scan

# Skip scanning — start from proposal writing
# (requires workspace/eligibility-report.json to already exist)
ao run proposal-only
```

## Agents

| Agent | Model | Role |
|-------|-------|------|
| **opportunity-scanner** | claude-haiku-4-5 | Searches funding databases and web for matching grants |
| **eligibility-checker** | claude-haiku-4-5 | Scores each opportunity against org eligibility criteria |
| **funder-researcher** | claude-sonnet-4-6 | Deep-dives funder priorities, past grants, strategic alignment |
| **proposal-writer** | claude-opus-4-6 | Drafts complete narrative — need, methodology, outcomes, eval, sustainability |
| **budget-analyst** | claude-sonnet-4-6 | Builds line-item budget with per-item narrative justifications |
| **peer-reviewer** | claude-sonnet-4-6 | Evaluates against 10 review criteria; issues pass/revise verdict |
| **package-assembler** | claude-haiku-4-5 | Compiles cover letter, final docs, and submission MANIFEST |

## AO Features Demonstrated

| Feature | Where |
|---------|-------|
| **Multi-agent pipeline** | 7 agents across 11 phases, each specialized by task type |
| **Multi-model routing** | Haiku (fast parsing), Sonnet (analysis), Opus (creative writing) |
| **Decision contracts** | Eligibility verdict (eligible/ineligible), review verdict (pass/revise) |
| **Rework loop** | peer-review → draft-proposal loop, max 2 cycles |
| **Manual approval gate** | executive-approval pauses for human sign-off |
| **Output contracts** | Structured JSON at every intermediate phase |
| **Command phases** | finalize phase validates output and prints checklist |
| **Multiple workflows** | grant-proposal (full), quick-scan, proposal-only |

## Requirements

### API Keys
- `ANTHROPIC_API_KEY` — for all Claude models (Haiku, Sonnet, Opus)

### MCP Servers
- `@modelcontextprotocol/server-filesystem` — read/write config, workspace, and output files
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning for alignment analysis

### Web Search
- Web search capability at the AO daemon level (used by opportunity-scanner and funder-researcher)
- No additional API key required if configured at daemon level

### Setup
```bash
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @modelcontextprotocol/server-sequential-thinking
```

## Configuration

### Organization Profile (`config/org-profile.yaml`)
Edit this file with your organization's real data before running:
- Mission, vision, description
- Contact information
- Geographic service area and target populations
- Programs with real outcome data
- Financial information (budget, revenue mix, indirect cost rate)
- Grant history and track record

### Funding Sources (`config/funding-sources.yaml`)
Add or remove funders based on:
- Your geographic area
- Your focus areas
- Your organization size
- Existing funder relationships

## Output Files

After a successful run, the `output/` directory contains:

| File | Description |
|------|-------------|
| `cover-letter.md` | Professional cover letter addressed to program officer |
| `proposal-final.md` | Complete proposal narrative (ready to submit) |
| `budget-final.json` | Machine-readable line-item budget |
| `budget-narrative-final.md` | Budget justification document |
| `org-capacity-statement.md` | 1-page organizational overview |
| `MANIFEST.md` | Submission checklist and instructions |

## Directory Structure

```
grant-writer/
├── .ao/workflows/
│   ├── agents.yaml           # 7 agent profiles
│   ├── phases.yaml           # 11 phase definitions
│   ├── workflows.yaml        # 3 workflow pipelines
│   └── mcp-servers.yaml      # filesystem + sequential-thinking
├── config/
│   ├── org-profile.yaml      # Organization data — edit before running
│   └── funding-sources.yaml  # Known funders and databases to check
├── templates/
│   └── proposal-template.md  # Proposal structure guide for writer agent
├── input/
│   └── sample-rfp.md         # Example RFP document
├── workspace/                # Created during run — intermediate artifacts
├── output/                   # Final submission package
├── CLAUDE.md                 # Agent context and instructions
└── README.md
```
