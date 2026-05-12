---
name: case-study
description: Write a detailed case study for a project by analyzing codebase, existing API data, and interviewing the user. Use when user says "write case study", "create case study", "case study for project", or wants to document a project.
---

# Case Study Writer

Generate detailed case studies for shifaul.dev by combining codebase analysis, API data, and user interview.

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

Use existing data as base, supplement with fresh analysis.

### 3. Analyze codebase

Read: README.md, package.json, key source files, docs/.
Extract:
- Project architecture
- Key technologies
- Feature set
- Business domain

### 4. User interview

Ask structured questions to gather narrative:

1. **Context**: "What problem were you solving? What was the situation?"
2. **Challenge**: "What were the main technical challenges?"
3. **Approach**: "How did you approach the solution? Any notable decisions?"
4. **Outcome**: "What results did you achieve? Metrics, impact?"
5. **Learnings**: "What would you do differently?"

### 5. Draft the case study

Structure:
```json
{
  "title": "Project Name: Case Study",
  "subtitle": "One-line summary",
  "sections": [
    {
      "heading": "Background",
      "content": "Context and problem statement"
    },
    {
      "heading": "The Challenge",
      "content": "Key challenges and constraints"
    },
    {
      "heading": "The Solution",
      "content": "Approach, architecture, key decisions"
    },
    {
      "heading": "Technical Deep Dive",
      "content": "Detailed technical implementation"
    },
    {
      "heading": "Results & Impact",
      "content": "Outcomes, metrics, user feedback"
    },
    {
      "heading": "Key Takeaways",
      "content": "Lessons learned, what would change"
    }
  ],
  "tags": ["relevant", "tags"],
  "images": ["optional", "screenshots", "diagrams"]
}
```

### 6. Review with user

Show draft, ask for edits. Iterate until satisfied.

### 7. Publish to API

```
PUT http://localhost:4000/api/projects/<slug>/case-study
Authorization: Bearer <token>
Content-Type: application/json

{
  "caseStudy": { ... }
}
```

## Style Guidelines

- Write in first person or third person (user preference)
- Conversational but professional tone
- Include specific numbers/metrics when available
- Use active voice
- Balance technical detail with business value

## Optional: Write to file

If user wants markdown file instead:
- Save to `case-study-<slug>.md`
- Use frontmatter for metadata:
```markdown
---
title: Case Study Title
date: YYYY-MM-DD
tags: [tag1, tag2]
---

# Case Study Title

...
```

## Rules

- Never fabricate metrics or claims
- Verify technical details against actual code
- Ask user to confirm all facts
- If API unavailable, work offline with file output