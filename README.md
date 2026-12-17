# ack-dev

Development guidance for [AWS Controllers for Kubernetes (ACK)](https://aws-controllers-k8s.github.io/community/), packaged as an [Agent Skill](https://agentskills.io) for use with AI coding tools.

## What is this?

This skill gives AI agents contextual expertise for ACK development tasks:

- Setting up ACK development environments
- Creating new controllers from scratch
- Adding new or missing resources to existing controllers
- Adding fields to CRDs with proper code generation
- Implementing cross-resource references
- Writing custom hooks and templates
- Writing E2E tests
- Debugging controller issues
- Creating release PRs for a controller

The guidance is distilled from ACK team practices, code reviews, and 84k+ documents including over 5k PRs and 5 years of Slack discussions. But the most valuable data source is you. If you find gaps, updates, or suggestions in the guidance, PRs are welcome! This is a team sport.

## Installation

The skill follows the open [Agent Skills](https://agentskills.io) standard. Installation varies by tool.

Clone the repo first (recommended as a peer to your other ACK repos, e.g. next to code-generator, runtime, etc):

```bash
cd /path/to/ack-dev-ws
git clone https://github.com/aws-controllers-k8s/ack-dev-skills.git
```

### Claude Code

Use the `--plugin-dir` flag to load the skill as a plugin:
```bash
claude --plugin-dir /path/to/ack-dev-ws/ack-dev-skills
```

The `.claude-plugin/plugin.json` in this repo provides the plugin metadata.

### Kiro

Symlink for auto-updates:
```bash
ln -s /path/to/ack-dev-ws/ack-dev-skills/skills/ack-dev ~/.kiro/skills/ack-dev
```

Or import in the IDE:
1. Open the Agent Steering & Skills panel
2. Click **+** > **Import a skill**
3. Enter: `https://github.com/aws-controllers-k8s/ack-dev-skills/tree/main/skills/ack-dev`

Note: UI import copies a snapshot. Re-import to update.


### Other Tools

For tools that support the [Agent Skills](https://agentskills.io) standard, point them at the `skills/ack-dev/` directory. For tools that use project-level instruction files (e.g., Cursor's `.cursor/rules/`, Gemini CLI's `GEMINI.md`), you can reference or incorporate content from `skills/ack-dev/SKILL.md` into your tool's format.

### Workspace root pointer (any tool)

If your ACK workspace root (the parent directory containing `code-generator/`, `runtime/`, controllers, etc.) has an `AGENTS.md`, add a pointer to help AI tools discover the guidance:

```markdown
Development guidance lives in `./ack-dev-skills/`. Install the skill or read
`./ack-dev-skills/skills/ack-dev/SKILL.md` for full context.
Setup: https://github.com/aws-controllers-k8s/ack-dev-skills
```

Or copy the `AGENTS.md` from this repo as a starting point.

## Usage

Once installed, the skill activates automatically when your request matches ACK development tasks:

```
Add the DatabaseName field to the RDS Instance CRD
Create a new controller for AWS Backup
Debug why my S3 bucket is stuck in Creating
Add the RepositoryCreationTemplate resource to the ECR controller
```

Note: Progressive disclosure may not work perfectly in all agent implementations — feel free to have your agent read all references directly.

### Add Resource Workflow

The `add-resource` workflow is an end-to-end orchestration that takes a new resource from investigation through working code with tests. It runs a **Plan → Review → Implement → Review → E2E test** loop with up to 4 iterations of refinement.

See [`workflows/add-resource.md`](workflows/add-resource.md) for full details.

#### Claude Code

Load the plugin and start the `add-resource` agent directly from your controller repo:

```bash
cd /path/to/sns-controller
claude --plugin-dir ../ack-dev-skills --agent ack-dev:add-resource "implement the Topic resource"
```

The `--agent` flag launches the orchestrator which spawns specialized subagents (planner, implementer, reviewer) and manages the review loop automatically. Run from the controller directory so paths are auto-detected.


Agents for the workflow roles can also be run individually. For example, the `ack-reviewer` role can be run via claude code with the below command.

```
claude --plugin-dir ../ack-dev-skills --agent ack-dev:ack-reviewer "Please review this this ACK PR for the <target-controller> <PR-link>"                
"
```

### Add Field Workflow

The `add-field` workflow is the field-scoped counterpart to `add-resource`. It runs the same **Plan → Review → Implement → Review → E2E test** loop, but targets a single new field on a resource that already exists rather than a whole new resource. It uses a dedicated field planner (`ack-field-planner`), where research diverges most, and reuses the generic `ack-implementer` / `ack-reviewer` agents for the rest.

See [`workflows/add-field.md`](workflows/add-field.md) for full details.

#### Claude Code

Load the plugin and start the `add-field` agent directly from your controller repo:

```bash
cd /path/to/backup-controller
claude --plugin-dir ../ack-dev-skills --agent ack-dev:add-field "add the EncryptionKeyArn field to the BackupVault resource"
```

For a single-pass alternative that also handles GitHub issue triage (no subagents), the `resolve-issue` skill classifies `kind/new-field` issues and resolves them inline via its Phase 2C.

### Fix Bug Workflow

The `fix-bug` workflow fixes one reported bug in an existing resource. It runs the same loop with a dedicated bug planner (`ack-bug-planner`) that finds the root cause and plans a failing unit test, and it can stop after planning when the bug shouldn't be fixed here.

See [`workflows/fix-bug.md`](workflows/fix-bug.md) for full details.

#### Claude Code

```bash
cd /path/to/s3-controller
claude --plugin-dir ../ack-dev-skills --agent ack-dev:fix-bug "fix the bug in issue.md for the Bucket resource"
```

## Contributing

This skill is maintained by the ACK team and updated based on real development experience.

We incorporate learnings from controller development, customer feedback, and team discussions to continually improve our outcomes, and would love your input as well.

**To contribute:**
1. Clone this repo.
2. Use the skill during your ACK development work.
3. After some work, ask your agent to surface gaps and learnings.
4. Ask your agent to update relevant files to improve the skill based on those learnings.
5. Cut a PR and improve the skill for all!


## Structure

```
workflows/                      # Multi-phase orchestration definitions
├── add-resource.md             # Plan → Review → Implement → Review → E2E loop (new resource)
├── add-field.md                # Same loop, scoped to adding a field to an existing resource
└── fix-bug.md                  # Same loop, scoped to fixing one bug in an existing resource

agents/                         # Claude Code subagent definitions (plugin mode)
├── add-resource.md             # Orchestrator — spawns resource planner/implementer/reviewer
├── add-field.md                # Orchestrator — spawns field planner/implementer/reviewer
├── fix-bug.md                  # Orchestrator — spawns bug planner/implementer/reviewer
├── ack-planner.md              # Plans new-resource configuration
├── ack-implementer.md          # Writes code, hooks, tests (resource or field)
├── ack-reviewer.md             # Reviews plans and implementations (resource or field)
├── ack-field-planner.md        # Plans a single field addition
└── ack-bug-planner.md          # Plans a single bug fix

roles/                          # Role SOPs (tool-agnostic, used by both agents and Kiro)
├── planner.md                  # Resource planner methodology
├── field-planner.md            # Field planner methodology (research diverges most)
├── bug-planner.md              # Bug planner methodology (root cause + reproduction test)
├── implementer.md              # Generic implementer methodology (resource + field)
├── reviewer.md                 # Generic reviewer methodology (plan + implementation)
└── schemas/                    # Structured output schemas for role handoffs
    ├── plan-output.md          # New-resource plan schema
    ├── field-plan-output.md    # Add-field plan schema
    ├── bug-plan-output.md      # Fix-bug plan schema
    └── review-output.md        # Reviewer output schema (shared)

skills/ack-dev/                 # Agent Skill directory
├── SKILL.md                    # Core instructions and common workflows
├── scripts/                    # Repetitive tasks or things we want to be deterministic
│   ├── build-controller.sh     # Build controller with correct env vars
│   ├── verify-build.sh         # Post-build sanity checks
│   └── setup-e2e.sh            # E2E test environment setup
└── references/
    ├── environment-setup.md    # Dev environment setup
    ├── code-generation.md      # Code-gen internals and wrapper handling
    ├── testing.md              # E2E test patterns and file structure
    ├── contributing-codegen.md # Contributing to the code-generator
    ├── pr-workflow.md          # PR ordering and review guidance
    ├── pr-description.md       # How to write PR descriptions for reviewers
    └── troubleshooting.md      # Common issues, debugging, resources

skills/resolve-issue/           # Issue triage and resolution skill
└── SKILL.md                    # End-to-end issue workflow (triage → classify → fix)

references/                     # Shared reference docs (available to all skills)
├── generator-yaml-reference.md # Complete generator.yaml option docs
├── bug-fix-patterns.md         # Common root causes and fixes
├── new-resource-checklist.md   # Feasibility checks and config decisions
├── field-addition.md           # Field-specific implementer/reviewer specifics
├── bug-fix.md                  # Bug-fix implementer/reviewer specifics
└── sdk-version-resolution.md   # Resolving/reading the correct SDK model version
```

## License

Apache-2.0 - See [LICENSE](LICENSE)
