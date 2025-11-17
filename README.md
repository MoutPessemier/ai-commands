# AI Commands Collection

A collection of powerful slash commands for AI tools (e.g., Claude Code, Cursor) that streamline development workflows, from planning and implementation to testing and security reviews.

## Available Commands

### Planning & Specification

#### `/brainstorm [idea]`

Iteratively develop a detailed specification through guided Q&A sessions.

**Usage:**

```
/brainstorm Build a task management system with real-time collaboration
```

**What it does:**

- Asks one focused question at a time to explore your idea
- Builds on previous answers to dig deeper into requirements
- Generates a comprehensive `spec.md` with goals, user stories, requirements, and implementation phases
- Ensures all aspects are covered before development begins

**Output:** `spec.md` with overview, requirements, technical considerations, and phases

---

#### `/plan [spec-file]`

Transform a specification into a detailed, step-by-step implementation blueprint.

**Usage:**

```
/plan spec.md
```

**What it does:**

- Analyzes the spec and breaks it into small, iterative chunks
- Reviews codebase patterns and conventions
- Creates phased implementation plan with specific tasks
- Generates LLM prompts for each implementation step
- Ensures incremental progress with proper integration

**Output:**

- `plan.md` - Detailed implementation blueprint with phases, tasks, and testing strategy
- `todo.md` - Trackable checklist for implementation progress

---

#### `/read-issue [notion-url]`

Analyze a Notion ticket and create an actionable implementation plan.

**Usage:**

```
/read-issue https://notion.so/workspace/ticket-id
```

**What it does:**

- Fetches ticket details from Notion using MCP
- Extracts requirements and acceptance criteria
- Analyzes relevant code locations in your codebase
- Identifies potential gotchas and dependencies
- Creates step-by-step implementation plan

**Output:** Structured plan with requirements, code locations, implementation steps, and questions

_Remark:_ This command can easily be adapted for other ticketing systems by modifying the ticket fetching step.

---

### Code Analysis

#### `/line-count`

Analyze project size with detailed line-of-code metrics.

**Usage:**

```
/line-count
```

**What it does:**

- Counts lines across all relevant files by category
- Excludes dependencies, build outputs, and generated files
- Calculates test-to-production code ratios
- Provides insights on code distribution and health

**Output:** Detailed breakdown by language, file type, and purpose with test coverage ratios

---

#### `/security-review`

Comprehensive security audit with remediation guidance.

**Usage:**

```
/security-review
```

**What it does:**

- Analyzes code for OWASP Top 10 vulnerabilities
- Checks authentication, authorization, and input validation
- Reviews cryptographic implementations and dependencies
- Identifies security misconfigurations
- Provides exploit scenarios and remediation code

**Output:**

- Executive summary with risk assessment
- Categorized vulnerabilities by severity (Critical/High/Medium/Low)
- Code snippets showing vulnerable and secure implementations
- Remediation roadmap with timeline
- Compliance considerations (GDPR, SOC 2, HIPAA)

---

### Testing

#### `/find-missing-tests`

Identify test coverage gaps and create Notion tickets for them.

**Usage:**

```
/find-missing-tests
```

**What it does:**

- Analyzes codebase for untested functions and edge cases
- Identifies missing unit, integration, and E2E tests
- Categorizes by priority (High/Medium/Low)
- Creates tracking tickets in Notion

**Output:**

- Test coverage analysis with specific missing tests
- Priority-ranked list of gaps
- Notion tickets for tracking remediation

---

### Session Management

#### `/session-summary`

Generate comprehensive summary of your Claude Code session.

**Usage:**

```
/session-summary
```

**What it does:**

- Analyzes entire conversation history
- Tracks all actions taken and files modified
- Calculates conversation metrics and tool usage
- Estimates token usage and costs
- Identifies efficiency patterns and improvement opportunities
- Generates follow-up items

**Output:** `session_{slug}_{timestamp}.md` with:

- Session overview and key actions
- Efficiency analysis and time breakdown
- Cost analysis with optimization suggestions
- Technical insights and lessons learned
- Process improvement recommendations
- Follow-up items and next steps

---

## Installation

### Claude Code

These command files can be placed in your Claude Code commands directory (typically `.claude/commands/`) to make them available as slash commands.

To make these commands available globally, put them in your user commands folder (e.g., `~/.claude/commands/`).

### Cursor

These commands can be added to your Cursor AI commands setup by placing them in the appropriate commands folder (`.cursor/commands`).

To make these commands available globally, put them in your user commands folder (e.g., `~/.cursor/commands/`).

## Requirements

Some commands require additional setup:

- **Notion commands** (`/read-issue`, `/find-missing-tests`): Requires Notion MCP integration
- **All commands**: Work best with Claude Sonnet or better models for complex analysis

## Best Practices

1. **Start with `/brainstorm`** for new projects to flesh out requirements
2. **Use `/plan`** to break down complex specifications into manageable tasks
3. **Run `/security-review`** before major releases or deployments
4. **Execute `/find-missing-tests`** regularly to maintain test coverage
5. **Call `/session-summary`** at the end of productive sessions to capture insights and costs
