# case-study skill

**Purpose**: Write detailed case studies for [shifaul.dev](https://shifaul.dev) blog by analyzing codebases, git history, and data. Auto-generate from evidence, review with user.

## What it does

1. Identifies the project (from API or user input)
2. Fetches existing project data from shifaul.dev API
3. Deep analyzes codebase, git history, and docs
4. Auto-generates answers from evidence (no manual interview)
5. Presents draft with sources cited
6. Reviews with user for corrections
7. Publishes to blog-posts API

## Setup

Token shared from `add-project` skill at `~/.claude/skills/add-project/.token`

## Usage

Trigger by saying:
- "write case study"
- "create case study"
- "case study for project"
- "document this project"

## Auto-generation Sources

Priority order:
1. **README.md** - purpose, features, problem statement
2. **git log** - timeline, commits, feature arcs
3. **package.json** - tech stack
4. **docs/** - architecture, ADRs
5. **src/** - implementation details
6. **PR descriptions** - feature context

## What it extracts

From each source, auto-generates answers to:
- **Context**: What problem was this solving?
- **Challenge**: What were the main obstacles?
- **Approach**: How was it built?
- **Outcome**: What was achieved?
- **Learnings**: What was learned?

## Review Process

Draft is presented with evidence citations:
```
I found this from:
- README: "..." (line X)
- git commit abc123: "..."
- src/architecture.ts: "..."
```

User confirms or corrects each section.

## API

```
POST http://localhost:4000/api/blog-posts
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Case Study: Project Name",
  "slug": "project-slug-case-study",
  "content": "markdown content",
  "thumbnail": "image_url",
  "tags": ["case-study", "tech", "domain"],
  "published": true
}
```

## Case Study Structure

- **Background** - Context from README + git origins
- **The Challenge** - Obstacles from commits + complexity
- **The Solution** - Approach from feature commits + docs
- **Technical Deep Dive** - Implementation from code
- **Results & Impact** - Outcomes from metrics
- **Key Takeaways** - Learnings from ADR + retrospectives

## Rules

- Never fabricate - if evidence missing, ask user
- Always cite sources for key claims
- Verify all facts with user before publish
- If API unavailable, output markdown file