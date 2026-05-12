# case-study skill

**Purpose**: Write detailed case studies for [shifaul.dev](https://shifaul.dev) blog by analyzing codebases and interviewing the user.

## What it does

1. Identifies the project (from API or user input)
2. Fetches existing project data from shifaul.dev API
3. Analyzes the codebase (README, source files, architecture)
4. Interviews user for narrative (context, challenges, approach, outcomes)
5. Drafts a structured case study
6. Publishes to blog-posts API

## Setup

Token shared from `add-project` skill at `~/.claude/skills/add-project/.token`

## Usage

Trigger by saying:
- "write case study"
- "create case study"
- "case study for project"
- "document this project"

## Workflow

1. **Identify project** - ask user or query API for their projects
2. **Fetch existing data** - GET from `/api/projects?owner=me`
3. **Analyze codebase** - README, package.json, source files
4. **User interview** - structured questions for narrative
5. **Draft** - structured sections (Background, Challenge, Solution, Results, Takeaways)
6. **Review** - show draft, iterate with user
7. **Publish** - POST to `/api/blog-posts`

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

- **Background** - Context and problem statement
- **The Challenge** - Key challenges and constraints
- **The Solution** - Approach, architecture, decisions
- **Technical Deep Dive** - Implementation details
- **Results & Impact** - Outcomes, metrics
- **Key Takeaways** - Lessons learned

## Interview Questions

1. What problem were you solving?
2. What were the main technical challenges?
3. How did you approach the solution?
4. What results did you achieve?
5. What would you do differently?

## Style

- Conversational but professional
- Include specific metrics
- Active voice
- Balance tech with business value
- Never fabricate facts - verify against code

## Output Options

- **Published** - POST to blog-posts API (default)
- **Draft** - `"published": false` to save as draft
- **File** - Write to `case-study-<slug>.md` with markdown