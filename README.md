# Solid Skills

Professional software engineering skills for AI coding agents. Transforms code into senior-engineer quality software through SOLID principles, TDD, clean code practices, and professional software design.

Skills follow the [Agent Skills](https://github.com/anthropics/agent-skills) format.

## Available Skills

### solid

Transform junior-level code into senior-engineer quality software. Applicable to any object-oriented language: **Java, Kotlin, Dart, TypeScript, C#, Python**, and others.

**Use when:**

- Writing any code (features, fixes, utilities)
- Refactoring existing code
- Planning or designing architecture
- Reviewing code quality
- Debugging issues
- Creating tests
- Making design decisions

**Core principles:**

| Principle | Focus |
|-----------|-------|
| TDD | Red-Green-Refactor cycle, tests before code |
| SOLID | Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion |
| Clean Code | Meaningful names, small functions, no comments needed |
| Design Patterns | Creational, Structural, Behavioral patterns |
| Architecture | Vertical slicing, dependency rule, clean architecture |

**Reference documentation included:**

- `solid-principles.md` - SOLID principles with TypeScript examples
- `tdd.md` - Test-Driven Development practices
- `testing.md` - Testing strategies and patterns
- `clean-code.md` - Clean code guidelines
- `code-smells.md` - Code smell detection and fixes
- `design-patterns.md` - GoF patterns with examples
- `architecture.md` - Clean architecture principles
- `object-design.md` - Object stereotypes and responsibilities
- `complexity.md` - Managing essential vs accidental complexity

**Key features:**

- Enforces TDD workflow (write failing test first)
- Detects and fixes code smells automatically
- Applies SOLID principles to every class and function
- Uses value objects for domain primitives (IDs, emails, money)
- Follows Law of Demeter and Tell Don't Ask
- Keeps methods under 10 lines, classes under 50 lines

## Installation

```bash
npx skills add ramziddin/solid-skills
```

## Usage

### As a Skill (Single Invocation)

Skills are automatically available once installed. The agent will use them when relevant tasks are detected.

**Examples:**

- "Implement a user registration feature"
- "Refactor this service to follow SOLID principles"
- "Review this code for quality issues"
- "Add tests for this module"
- "Design the architecture for a payment system"

### As an Agent (Multi-Turn Persistent)

For long-running development where SOLID principles must stay active across 100+ turns:

```bash
copilot --agent ps-solid-agent "Build a shopping cart feature in Java with TDD"
```

The **ps-solid-agent** keeps principles active throughout your entire session. Recommended for:

- ✓ Fleet autopilot development (multi-turn, long-running)
- ✓ Feature development with strict quality enforcement
- ✓ Refactoring campaigns
- ✓ Architecture planning sessions
- ✓ Code quality reviews
- ✓ Teaching junior developers

**Agent file:** `agents/ps-solid-agent.agent.md` (generated from `skills/ps-solid/SKILL.md`)

## Repository Structure

```
solid-skills/
├── README.md              # This file
├── skills/
│   └── ps-solid/
│       ├── SKILL.md                 # Main skill instructions
│       └── references/              # Supporting documentation (9 files)
│           ├── solid-principles.md
│           ├── tdd.md
│           ├── testing.md
│           ├── clean-code.md
│           ├── code-smells.md
│           ├── design-patterns.md
│           ├── architecture.md
│           ├── object-design.md
│           └── complexity.md
└── agents/
    └──ps-solid-agent.agent.md            # Agent definition (discoverable by Copilot CLI)
```

## Credits

- Clean code practices in `clean-code.md` include concepts from the **"Clean Code" course summary** by [Academind GmbH / Maximilian Schwarzmuller](https://academind.com) (c) 2020.

## License

MIT
