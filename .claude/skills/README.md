# shipkit-claude-skills

# Spec-Driven Development Skills

A collection of Claude Code skills that implement a structured, spec-driven development workflow. These skills work together to ensure consistent, high-quality implementation of features defined in a project roadmap.

## Overview

This workflow is designed for projects that use:
- A **roadmap** (`ai_docs/prep/roadmap.md`) defining phases and subsections
- **Task documents** (`ai_docs/tasks/XXX_feature_name.md`) for each implementation
- A **task template** (`ai_docs/dev_templates/task_template.md`) ensuring consistency

The skills automate the repetitive parts of the development loop while preserving human decision-making at critical points.

---

## The Skills

| Skill | Purpose | Trigger Phrases |
|-------|---------|-----------------|
| **prep-section** | Analyze a Phase for dependencies and implementation order | "prep section", "prepare phase", "prep Phase 7" |
| **subsection-task** | Start implementing a subsection with impact analysis and Q&A | "start subsection", "work on Phase X, Y" |
| **confidence-check** | Validate 95%+ confidence before implementation | "confidence check", "ask for more details" |
| **code-review** | Post-implementation review with prioritized fixes | "code review", "review changes" |
| **status-update** | Update task document and roadmap with results | "status update", "update task XXX" |
| **commit-push** | Commit with descriptive message and push | "commit and push", "push changes" |

---

## The Development Loop

```
┌─────────────────────────────────────────────────────────────────┐
│                    FOR EACH PHASE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. "prep Phase X"                                              │
│      └── Analyzes dependencies                                  │
│      └── Outputs implementation order                           │
│      └── Saves to ai_docs/scratch/PhaseX-workflow.md            │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              FOR EACH SUBSECTION                         │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                          │   │
│  │  2. "start subsection Phase X, Subsection Y"             │   │
│  │      └── Reads roadmap and task template                 │   │
│  │      └── Analyzes impact on settled work                 │   │
│  │      └── Asks clarifying questions (A/B/C format)        │   │
│  │      └── Presents implementation options                 │   │
│  │      └── Creates task document                           │   │
│  │                                                          │   │
│  │  3. "confidence check"                                   │   │
│  │      └── Evaluates confidence per item                   │   │
│  │      └── Surfaces uncertainties                          │   │
│  │      └── Asks follow-up questions if <95%                │   │
│  │      └── Gates implementation readiness                  │   │
│  │                                                          │   │
│  │  4. [IMPLEMENT]                                          │   │
│  │      └── Standard Claude Code implementation             │   │
│  │      └── Follow task document phases                     │   │
│  │                                                          │   │
│  │  5. "code review"                                        │   │
│  │      └── Reviews all changed files                       │   │
│  │      └── Runs linting/type checking                      │   │
│  │      └── Identifies issues (Critical/Important/Minor)    │   │
│  │      └── Presents prioritized fix list                   │   │
│  │                                                          │   │
│  │  6. "status update for task XXX"                         │   │
│  │      └── Updates task document with results              │   │
│  │      └── Updates roadmap with completion status          │   │
│  │      └── Documents design decisions (the "why")          │   │
│  │                                                          │   │
│  │  7. "commit and push"                                    │   │
│  │      └── Stages all changes                              │   │
│  │      └── Generates conventional commit message           │   │
│  │      └── Presents for approval                           │   │
│  │      └── Pushes to remote                                │   │
│  │                                                          │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Detailed Skill Usage

### 1. prep-section

**When to use:** At the start of a new Phase, before implementing any subsections.

**What it does:**
- Reads the roadmap to find the Phase
- Analyzes dependencies between subsections
- Determines optimal implementation order
- Saves workflow to `ai_docs/scratch/Phase{N}-workflow.md`

**Example:**
```
You: "prep Phase 7"

Claude:
## Phase 7 Implementation Workflow

### Sequential Order
1. Tags & Stars Schema (High complexity - blocks all)
2. Tags & Stars Actions (Medium - blocks UI)
3. My Library Page (Medium)
4. Shared with Me Page (Medium)
5. Certified Prompts Page (Low)

Workflow saved to ai_docs/scratch/Phase7-workflow.md
```

---

### 2. subsection-task

**When to use:** When starting work on a specific subsection.

**What it does:**
- Extracts Phase and Subsection from your request
- Reads roadmap and task template
- Identifies settled/completed work that might be impacted
- Applies "material change filter" (only flags correctness/scalability/safety issues)
- Asks clarifying questions with A/B/C options
- Presents implementation preview options
- Delegates to task-creator skill for file creation

**Example:**
```
You: "start subsection Phase 7, My Library Page"

Claude:
Reading roadmap... Found Phase 7 → My Library Page

**Settled Work Analysis:**
- Phase 3: Prompt schema ✓
- Phase 6A: Prompt Studio components ✓

No change proposals required — this subsection does not materially impact any settled work.

**Q1: Pagination Strategy**
How should the library handle large prompt collections?

- **Option A:** Infinite scroll with virtual list
- **Option B:** Traditional pagination (20 items per page)
- **Option C:** Load more button

*My recommendation: Option B* - Simpler implementation, better for SEO if needed later.

...
```

---

### 3. confidence-check

**When to use:** After questions are answered but before implementation.

**What it does:**
- Reviews all plans and decisions
- Evaluates confidence level per item
- Flags anything below 95%
- Asks additional questions to resolve gaps
- Gates implementation (won't proceed until 95%+ on all items)

**Example:**
```
You: "confidence check"

Claude:
## Confidence Evaluation

| Item | Confidence | Gap |
|------|------------|-----|
| Database queries | 98% | — |
| Component structure | 95% | — |
| Filter logic | 87% | Unclear: include archived? |

**Q1: Archived Prompts in Filters**
Should the status filter include "Archived" as an option?

- **Option A:** Yes, show archived with visual distinction
- **Option B:** No, archived prompts are hidden by default
- **Option C:** Separate "Show archived" toggle

*My recommendation: Option C* - Cleaner default view, explicit user choice.
```

---

### 4. code-review

**When to use:** After implementation is complete, before updating documentation.

**What it does:**
- Lists all files created/modified in the session
- Reviews each file for correctness, quality, architecture
- Checks for unintended changes to settled work
- Runs linting and type checking
- Categorizes issues by severity
- Presents prioritized fix list for approval

**Example:**
```
You: "code review"

Claude:
## Code Review Summary

**Files Reviewed:** 6 created, 2 modified
**Linting:** ✅ Pass
**Type Check:** ✅ Pass
**Settled Work:** ✅ No unintended changes

### Issues Found

🟡 **Important (should fix)**
1. Missing loading state in PromptCard — `components/library/PromptCard.tsx:45`
2. Unused import — `app/(protected)/library/page.tsx:3`

🟢 **Minor (nice to have)**
3. Consider extracting filter logic to custom hook

**Approve fixes?** (fix all / fix 1,2 / skip)
```

---

### 5. status-update

**When to use:** After code review and fixes, before committing.

**What it does:**
- Updates the task document with completion status
- Updates the roadmap with ✅ COMPLETED markers
- Documents design decisions with rationale
- Records any deferred items
- Cross-references files and changes

**Example:**
```
You: "status update for task 027"

Claude:
## Status Update Complete

**Task Document:** ai_docs/tasks/027_my_library_page.md
- Added: 8 completed items, 3 design decisions
- Deferred: 1 item (bulk export → Phase 8)

**Roadmap:** ai_docs/prep/roadmap.md
- Updated: Phase 7 → My Library Page
- Status: ✅ COMPLETED (2025-01-15)

Ready for: commit and push
```

---

### 6. commit-push

**When to use:** At the end of a subsection implementation.

**What it does:**
- Checks git status
- Reviews all changes
- Stages everything
- Generates conventional commit message with:
  - Type (feat/fix/refactor/docs/chore)
  - Scope (phase/feature)
  - Description
  - Task document reference
- Presents for approval
- Commits and pushes

**Example:**
```
You: "commit and push"

Claude:
## Proposed Commit

**Branch:** main
**Files:** 6 added, 2 modified

**Message:**
feat(phase-7): implement My Library page

- Add prompt listing with status filtering
- Implement search functionality
- Create PromptCard and PromptList components
- Add empty state for new users

Task: ai_docs/tasks/027_my_library_page.md

**Approve this commit?** (yes / edit / abort)
```

---

## Key Principles

### Material Change Filter
Skills only propose changes to settled work if they affect:
- **Correctness** — Would cause bugs or wrong behavior
- **Scalability** — Would cause performance issues at scale
- **Safety** — Would cause security or data integrity issues

Changes are **NOT** proposed for:
- Elegance or refactoring opportunities
- Stylistic improvements
- Speculative future needs

### Options Format
All clarifying questions use a consistent format:
```
**Q[N]: [Topic]**

[Context]

- **Option A:** [Description]
- **Option B:** [Description]
- **Option C:** [Description]

*My recommendation: Option [X]* - [Rationale]
```

### Explicit Approval Gates
Skills never proceed without explicit user approval at key points:
- Implementation preview (A/B/C choice)
- Code review fixes
- Commit message

### Documentation First
The workflow ensures all decisions are documented:
- Task documents capture the "why" for design decisions
- Roadmap tracks completion status
- Commit messages reference task documents

---

## Directory Structure

```
.claude/
└── skills/
    ├── README.md                    # This file
    ├── prep-section/
    │   └── SKILL.md
    ├── subsection-task/
    │   └── SKILL.md
    ├── confidence-check/
    │   └── SKILL.md
    ├── code-review/
    │   └── SKILL.md
    ├── status-update/
    │   └── SKILL.md
    ├── commit-push/
    │   └── SKILL.md
    └── task-creator/                # Prerequisite skill
        └── SKILL.md

ai_docs/
├── prep/
│   └── roadmap.md                   # Project roadmap
├── dev_templates/
│   └── task_template.md             # Task document template
├── tasks/
│   └── XXX_feature_name.md          # Task documents
└── scratch/
    └── PhaseX-workflow.md           # Generated workflow files
```

---

## Prerequisites

These skills assume:
1. A `task-creator` skill exists in `.claude/skills/task-creator/`
2. A roadmap exists at `ai_docs/prep/roadmap.md`
3. A task template exists at `ai_docs/dev_templates/task_template.md`
4. The `ai_docs/tasks/` directory exists for task documents

---

## Quick Reference

| I want to... | Say... |
|--------------|--------|
| Plan a phase | "prep Phase 7" |
| Start a subsection | "start subsection Phase 7, My Library Page" |
| Validate before coding | "confidence check" |
| Review my code | "code review" |
| Update documentation | "status update for task 027" |
| Commit my changes | "commit and push" |
