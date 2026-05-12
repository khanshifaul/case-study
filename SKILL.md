---
name: case-study
description: Write a detailed case study for a project by analyzing codebase, git history, and existing API data. Auto-generate content from evidence, then review with user. Use when user says "write case study", "create case study", "case study for project", or wants to document a project.
---

# Case Study Writer

Generate detailed case studies for shifaul.dev by analyzing code and data. Auto-extract narrative, review with user.

## Setup

Token stored at `~/.claude/skills/add-project/.token` (shared with add-project skill).

## Workflow

### 1. Identify the project

Ask user: "Which project do you want a case study for?"
- If project name provided → query API for existing data
- If no name → show list from user's projects via API

### 2. Fetch existing data (optional)

If project exists in shifaul.dev API:
```
GET http://localhost:4000/api/projects?owner=me
Authorization: Bearer <token>
```

Use existing data as base.

### 3. Deep codebase analysis

Read and extract from multiple sources:

**From README:**
- Project description, features, tech stack
- Problem statement, goals
- Installation/setup instructions

**From source code:**
- Architecture patterns
- Key technologies (from package.json, imports)
- Design decisions evident in code

**From git history:**
```
git log --oneline -50
git log --all --grep="fix\|feat\|refactor" --oneline
git shortlog -sn | head -20
```
- Commits as narrative arc
- Feature timeline
- Major milestones

**From docs/ directory:**
- Architecture docs
- Design documents
- Any ADR (Architecture Decision Records)

### 4. Auto-generate answers

From analysis, infer answers to:

1. **Context**: What problem was this solving?
   - Extract from README purpose, git initial commits
   - Look for "why" in docs or commit messages

2. **Challenge**: What were the main obstacles?
   - Extract from refactor commits, fix commits
   - Look for complexity in architecture docs
   - Check for migration PRs or significant rewrites

3. **Approach**: How was it built?
   - Extract from feature commits grouped by theme
   - Look for architecture decisions in commit messages
   - Find stack choices in package.json and tsconfig

4. **Outcome**: What was achieved?
   - Look for metrics in README or docs
   - Extract from deployment marks in commits
   - Check for user growth, performance stats in code

5. **Learnings**: What was learned?
   - Look for "lessons" in docs
   - Check ADR for decision rationale
   - Extract from retrospective commits

### 5. Draft the case study

Use extracted evidence to build:

```json
{
  "title": "Project Name: Case Study",
  "subtitle": "One-line summary",
  "sections": [
    {
      "heading": "Background",
      "content": "Context inferred from README + git origins"
    },
    {
      "heading": "The Challenge",
      "content": "Challenges extracted from commits + code complexity"
    },
    {
      "heading": "The Solution",
      "content": "Approach from feature commits + architecture docs"
    },
    {
      "heading": "Technical Deep Dive",
      "content": "Implementation details from source analysis"
    },
    {
      "heading": "Results & Impact",
      "content": "Outcomes from metrics in docs + code"
    },
    {
      "heading": "Key Takeaways",
      "content": "Learnings from ADR + retrospective docs"
    }
  ],
  "tags": ["relevant", "tags"],
  "images": ["extracted", "from", "readme"]
}
```

### 6. Review with user

**Present draft with sources cited:**
```
I found this from:
- README: "..." (line X)
- git commit abc123: "..."
- src/architecture.ts: "..."
```

**Ask for corrections:**
1. "Is the context accurate?"
2. "Did I miss any major challenges?"
3. "Are the outcomes correct?"
4. "What would you add or change?"

**Iterate** until user approves.

### 7. Publish to API

```bash
curl -X POST http://localhost:4000/api/blog-posts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Case Study: <Project Name>",
    "slug": "<project-slug>-case-study",
    "content": "<markdown content>",
    "thumbnail": "<image_url>",
    "tags": ["case-study", "<tech>", "<domain>"],
    "published": true
  }'
```

Or POST as draft:
```
"published": false
```

## Evidence Sources Priority

1. README.md - project purpose and features
2. git log --oneline - timeline and features
3. package.json - tech stack
4. docs/ - architecture and decisions
5. src/ key files - implementation details
6. PR descriptions - feature context
7. Source code comments - design rationale

## Style Guidelines

- Write in first person or third person (user preference)
- Conversational but professional tone
- Include specific numbers/metrics when available
- Use active voice
- Balance technical detail with business value
- Always cite evidence source for key claims

## Rules

- **Never fabricate** - if evidence not found, say "I couldn't find info about X, can you add?"
- **Cite sources** - show where each claim came from
- **Ask for gaps** - if analysis incomplete, ask user to fill
- **Verify with user** - all facts must be confirmed before publish
- If API unavailable, output markdown file instead