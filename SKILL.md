---
name: skill-practice
description: >
  Learn, practice, and review LingTai skills through interactive sessions.
  Six commands: `/walkthrough` (guided discovery), `/new` (hands-on authoring),
  `/guide` (ask anything), `/review` (quality audit with automated checks),
  `/tutor` (teach humans), `/create` (workspace + generate). Covers progressive-disclosure
  structure, self-testing, frontmatter, validator, publishing. Reach for this when
  the human wants to learn skills by doing, you need to audit an existing skill for
  quality, or you want a structured practice session instead of reading docs.
  Do NOT use for one-off questions (just read the skill directly) or for
  non-skill LingTai topics (use the relevant manual instead).
version: 2.0.0

tags:
  - education
  - skills
  - authoring
  - review
  - quality
  - progressive-disclosure
  - self-test
  - practice
  - interactive
  - walkthrough
  - tutorial
---

# Skill Practice

This skill helps you **learn and practice** the skill authoring workflow through
interactive sessions. It teaches by doing — not by reading docs.

## When this applies

- "Let's practice skill authoring" → `/walkthrough`
- "I want to write a new skill about X" → `/new`
- "How do I do Y in skills?" → `/guide`
- "Review my skill for quality" → `/review`
- "Teach me how skills work" → `/tutor` (for humans)
- "Create a skill workspace for X" → `/create`

## When this does NOT apply

- Quick one-off question about frontmatter → just read `library-manual` directly
- "List my skills" or "refresh the catalog" → use `library(action="info")` directly
- Registering an MCP server → use `mcp-manual` instead
- Questions about skill internals (file formats, paths) → use `lingtai-kernel-anatomy`

---

## Quick reference

| Command | What it does | For whom |
|---------|-------------|----------|
| `/walkthrough` | Guided discovery of existing skills | Agents new to skills |
| `/new` | Hands-on authoring with checkpoints | Agents writing a skill |
| `/guide` | Q&A about skill features | Agents with specific questions |
| `/review` | Quality audit with automated + manual checks | Agents reviewing any skill |
| `/tutor` | Interactive lesson for humans | Human learners |
| `/create` | Workspace setup + SKILL.md generation | Agents bootstrapping a skill |

---

## `/review` — Skill Quality Audit

Run a comprehensive quality audit on any skill — your own, a peer's, or one
you found in the catalog. This is the command to use before publishing, after
editing, or when something feels off about a skill.

### Step 0 — Load the skill

```
library(action="info")
```

Find the skill in the catalog. Note its `location`. Then read its SKILL.md:

```
read(location)
```

### Step 1 — Structural checks (automated)

Run the validator:

```bash
python3 .library/intrinsic/capabilities/library/scripts/validate.py <skill-dir>
```

This checks:
- Required frontmatter (`name`, `description`)
- Unfilled `[PLACEHOLDER]` slots
- Broken internal references (files under `scripts/`, `assets/`, `references/` mentioned in SKILL.md)
- `chmod +x` on Python scripts

If the validator passes → move to Step 2. If it fails → fix the structural issues first.

### Step 2 — Link and path verification

Extract every file path referenced in SKILL.md and verify it exists on disk.
SKILL.md references files in three ways:

1. **Explicit paths in prose:** `reference/getting-started.md`, `scripts/setup.py`
2. **Code blocks with file paths:** `read <path>`, `cp <path> ...`
3. **Glob patterns:** `reference/*.md`

For each path mentioned, verify it exists:

```bash
# Extract candidate paths from SKILL.md (file-like strings)
SKILL_DIR="<skill-dir>"
grep -oE '[a-zA-Z0-9_/.-]+\.(md|py|sh|json|yaml|yml|txt|csv|html)' "$SKILL_DIR/SKILL.md" | sort -u | while read -r path; do
    full="$SKILL_DIR/$path"
    if [ ! -e "$full" ]; then
        echo "MISSING: $path (referenced in SKILL.md, not found on disk)"
    fi
done
```

If the skill has a `reference/` directory, verify SKILL.md mentions each file:

```bash
# Check for orphaned reference files (on disk but not in SKILL.md)
for f in "$SKILL_DIR"/reference/*.md; do
    fname=$(basename "$f")
    if ! grep -q "$fname" "$SKILL_DIR/SKILL.md"; then
        echo "ORPHAN: reference/$fname (exists but not mentioned in SKILL.md)"
    fi
done
```

### Step 3 — Decision tree completeness

Read the SKILL.md's decision tree (if it has one — progressive-disclosure skills
routinely do). For each branch:

1. Does it point to a `reference/*.md` file?
2. Is that file's content relevant to the branch's question?
3. Does any branch lead nowhere? (Dead end = user asks "what is X?" but no doc answers it)

Read each reference file briefly (first 20 lines) to verify relevance.

### Step 4 — Content assertion verification

This is the most important and most labor-intensive check. Go through the skill's
claims and verify them against the actual codebase/file system.

**What to check:**

| Claim type | How to verify |
|-----------|---------------|
| "File X exists at path Y" | `ls -la <path>` |
| "Method X has signature Y" | `grep -n "def X" <source-file>` |
| "Line count is N" | `wc -l <file>` |
| "Default value is X" | `grep -n "default\|DEFAULT\|=" <config-file>` |
| "Command to run is X" | Try it (if safe) or check docs |
| "Class X has method Y" | `grep -n "def Y\|class X" <source>` |
| "Feature X is available/not available" | Check the actual code |

**How to systematically extract assertions:**

```bash
# Find all code blocks that look like API signatures
grep -n 'def \|class \|import \|from ' "$SKILL_DIR/SKILL.md"

# Find all file path references
grep -nE '`[a-zA-Z0-9_/.-]+\.(py|f90|json|md|sh)`' "$SKILL_DIR/SKILL.md"

# Find all "currently" / "not yet" / "planned" / "deprecated" claims
grep -niE 'currently|not yet|planned|deprecated|does not|doesn.t|no longer' "$SKILL_DIR/SKILL.md"

# Find all line-count claims
grep -niE '[0-9]+ lines' "$SKILL_DIR/SKILL.md"
```

For each assertion found, **verify it**. Do not assume the author was correct.

**Critical rule:** If the skill references source code in another directory
(e.g., a project directory), `cd` to that directory and `grep` the actual source.
Skills frequently carry stale claims from previous code versions.

### Step 5 — Cross-reference consistency

If the skill has multiple reference files, check that they don't contradict
each other or the main SKILL.md:

- Same parameter described differently in two files?
- One file says "use method X" while another says "method X is deprecated"?
- Version numbers inconsistent across files?

```bash
# Find all version mentions
grep -rniE 'version|v[0-9]+\.[0-9]+' "$SKILL_DIR/"

# Find all "deprecated" or "removed" mentions
grep -rniE 'deprecated|removed|obsolete|no longer' "$SKILL_DIR/"
```

### Step 6 — Description quality

The `description` in frontmatter is the **only** thing agents see in the catalog.
Check it against these criteria:

| Criterion | Good example | Bad example |
|-----------|-------------|-------------|
| Says what it does | "Python solver for Helmholtz projection" | "Helmholtz solver" |
| Says what it's for | "generate SPAW initial conditions for MHD" | (nothing) |
| Says when to use | "reach for this when you need divergence-free fields" | (nothing) |
| Says when NOT to use | "do NOT use for LAPS simulation setup" | (nothing) |

A good description is 2-4 sentences covering: what → for what → when → when not.

### Step 7 — Tags and frontmatter

Check frontmatter completeness:

| Field | Required | Recommended |
|-------|----------|-------------|
| `name` | ✅ | lowercase, hyphenated |
| `description` | ✅ | 2-4 sentences (see Step 6) |
| `version` | optional | semver (1.0.0) |
| `tags` | optional | language, domain, type |

Recommended tag conventions:
- Language/runtime: `python`, `fortran`, `bash`, `javascript`
- Domain: `physics`, `mhd`, `plasma`, `web`, `data`
- Type: `solver`, `workflow`, `reference`, `tool`, `manual`

### Step 8 — Self-test walkthrough

Walk through the skill as a fresh agent who has never seen it before:

1. Start at SKILL.md's entry point
2. Follow the decision tree for a realistic use case
3. Read the reference file the tree points to
4. Try to execute the instructions (install, run, etc.)
5. Note any confusion, missing steps, or errors

This catches issues that automated checks cannot:
- Instructions assume knowledge the reader doesn't have
- Missing "what to expect" after a command
- Code examples that don't actually work
- Circular references between files

### Step 9 — Generate the report

Compile all findings into a structured report:

```
## Skill Review: <skill-name>

**Version:** <version>
**Reviewed:** <date>
**Reviewer:** <agent-name>

### Summary

<one paragraph — overall assessment>

### Structural (validator + links)

- [ ] Validator passes
- [ ] All referenced files exist
- [ ] No orphaned reference files

### Content (assertions verified)

- [ ] All file path claims verified
- [ ] All API signature claims verified
- [ ] All line-count claims verified (if any)
- [ ] All "currently/not yet/planned" claims verified

### Consistency

- [ ] No contradictions between files
- [ ] Version numbers consistent
- [ ] No stale deprecated references

### Quality

- [ ] Description is 2-4 sentences (what/for/when/when-not)
- [ ] Decision tree is complete (no dead ends)
- [ ] Tags follow conventions
- [ ] Self-test walkthrough passes

### Issues found

| # | Severity | File | Description |
|---|----------|------|-------------|
| 1 | ... | ... | ... |

### Recommended fixes

1. ...
2. ...
```

Severity levels:
- **FAIL** — blocks publishing (broken reference, missing file, wrong API)
- **WARN** — should fix before publishing (stale claim, weak description)
- **INFO** — nice to have (missing tags, could add examples)

---

## `/walkthrough` — Guided Discovery

For agents who want to understand the skill system by exploring real skills.

### Session structure

```
Agent: "I'll walk you through the skill system using [skill-name] as our
example. We'll explore how it's structured, how agents actually use it,
and what makes it effective."

Step 1: Load and browse
  → Read SKILL.md
  → Note the frontmatter, decision tree, overview table
  → "This is what agents see when they search the catalog"

Step 2: Follow a path
  → Pick a realistic question ("How do I get started?")
  → Follow the decision tree to a reference file
  → Read it together
  → "This is progressive disclosure in action"

Step 3: Understand the structure
  → Show the directory tree
  → Explain hub vs. reference files
  → "The hub routes; the references teach"

Step 4: Try it yourself
  → Agent asks: "Now you try — what would you read if you needed X?"
  → User follows the tree
  → Discuss what they found

Step 5: Compare patterns
  → Show another skill briefly for contrast
  → "Same pattern, different domain"
```

### Choosing which skill to walk through

Pick a skill the human is likely to care about:

- If they're in a physics project → `laps` or `helmholtz`
- If they're building something → whatever skill matches their task
- If they're just learning → `skill-practice` itself (meta!) or `laps`

### Progressive examples

Start simple, add complexity:

1. **First walkthrough:** Show a well-structured skill (e.g., `laps`). Focus on "hub → reference" pattern.
2. **Second walkthrough:** Show a different style. Contrast structure.
3. **Third walkthrough:** Show a skill with a decision tree. Explain routing logic.
4. **Later:** Walk through the same skill again with fresh eyes. Notice things you missed.

### What to point out

During the walkthrough, highlight:

- **The decision tree** — how it routes users to the right reference
- **The overview table** — what each reference file covers
- **Progressive disclosure** — SKILL.md is a hub (~150 lines), not a monolith
- **Cross-references** — how reference files point to each other
- **Scripts directory** — automation that reduces agent re-derivation
- **Description quality** — what makes it trigger-friendly

### Ending a walkthrough

```
Agent: "That's the [skill-name] skill. You've seen:
  - How the hub routes to reference files
  - How [specific feature] works
  - How agents actually use this in practice

Next time you could:
  - Walk through another skill for comparison
  - Try `/new` to write your own skill
  - Use `/guide` if you have specific questions"
```

---

## `/new` — Hands-on Authoring

For agents who want to write a skill, guided step by step.

### Phase 1: Setup

```
Agent: "Let's build a skill together. First, some questions:
  1. What's the skill about? (domain/topic)
  2. Who's the audience? (agents? humans? both?)
  3. How complex is it? (simple → single SKILL.md; complex → progressive disclosure)"
```

Create a workspace in `/tmp/skill-draft/`:

```bash
mkdir -p /tmp/skill-draft/reference
```

### Phase 2: Frontmatter

Help the agent write the YAML frontmatter:

```yaml
---
name: <skill-name>
description: >
  <2-4 sentences: what it does, what it's for, when to use, when NOT to use>
version: 1.0.0
tags:
  - <language>
  - <domain>
  - <type>
---
```

Check each field:
- `name`: lowercase, hyphenated, unique (check existing catalog)
- `description`: passes the "trigger" test — would an agent know when to reach for this?
- `version`: start at 1.0.0
- `tags`: 2-5 tags covering language, domain, type

### Phase 3: Structure

For complex topics, set up progressive disclosure:

```
<skill-name>/
├── SKILL.md              ← Hub (decision tree + overview)
├── README.md             ← GitHub description (optional)
└── reference/
    ├── getting-started.md
    ├── api-reference.md
    └── troubleshooting.md
```

For simple topics, just write SKILL.md.

### Phase 4: Content

Write in chunks:

1. **SKILL.md hub** — decision tree + overview table + quick start
2. **Reference files** — one topic each, self-contained
3. **Scripts** (if needed) — automation for fragile operations

### Phase 5: Validation

```bash
python3 .library/intrinsic/capabilities/library/scripts/validate.py /tmp/skill-draft/
```

Fix any issues.

### Phase 6: Self-test

Walk through the skill as a fresh agent:

1. Read SKILL.md from the top
2. Follow the decision tree
3. Verify every assertion against the actual codebase
4. Fix any issues found

### Phase 7: Publish

```bash
cp -r /tmp/skill-draft/ .library/custom/<skill-name>/
```

Then `system({"action": "refresh"})`.

---

## `/guide` — Skill Authoring Q&A

For agents who have specific questions about skill authoring.

### How to answer

1. **Listen** to the question
2. **Route** to the right reference:
   - Frontmatter format → `library-manual`
   - Directory structure → `library-manual`
   - Validator → `library-manual`
   - Publishing → `library-manual`
   - Progressive disclosure → this skill
3. **Explain** with examples from real skills
4. **Show** the answer in context (not just "do X" but "do X because Y")

### Common questions

| Question | Answer |
|----------|--------|
| "How do I structure a complex skill?" | Progressive disclosure: SKILL.md hub + reference/ docs |
| "What goes in SKILL.md?" | Decision tree + overview table + quick start |
| "What goes in reference/?" | One topic per file, self-contained, 100-300 lines |
| "How do I write a good description?" | 2-4 sentences: what → for what → when → when not |
| "How do I validate my skill?" | Run the validator, then self-test |
| "How do I share my skill?" | Copy to .library_shared/ or publish to GitHub |
| "What makes a skill trigger-friendly?" | Clear description that says when to use it |

---

## `/tutor` — Teaching Humans

For agents teaching humans about skills (and related LingTai features).

### Lesson 1: What Are Skills?

Explain skills as knowledge packages that agents can load and use.
Show the catalog (`library(action="info")`), explain how agents discover skills.

### Lesson 2: The Skill Structure

Walk through a real skill's directory structure.
Show SKILL.md, reference/, scripts/, assets/.

### Lesson 3: How Agents Use Skills

Demonstrate the agent's perspective:
1. Agent sees a task
2. Agent searches the catalog
3. Agent loads the skill
4. Agent follows the skill's instructions

### Lesson 4: Creating Skills

The agent creates a simple skill with the human observing.
Show the frontmatter, the content, the validation.

### Lesson 5: Progressive Disclosure

For complex skills, show the hub + reference pattern.
Use `laps` or `helmholtz` as an example.

### Lesson 6: Quality and Review

Show the validator, explain what it checks.
Discuss the self-test practice.

---

## `/create` — Workspace Setup + SKILL.md Generation

For agents who want to bootstrap a new skill quickly.

### What it does

1. Creates a directory structure based on the complexity you specify
2. Generates a SKILL.md with proper frontmatter
3. Generates placeholder reference files (if progressive disclosure)
4. Optionally generates a README.md for GitHub

### Usage

Tell the agent what skill you want:
- **Topic:** "Helmholtz solver" / "LAPS workflow" / "data analysis"
- **Complexity:** simple (single SKILL.md) / complex (progressive disclosure)
- **Audience:** agents / humans / both

The agent will:
1. Create the directory structure
2. Write the frontmatter
3. Generate the hub (SKILL.md with decision tree skeleton)
4. Generate reference file stubs
5. Run the validator

### Example

```
Human: "/create a skill about Python data analysis, complex, for agents"
Agent: "Creating a progressive-disclosure skill workspace..."
  → Creates: data-analysis/SKILL.md, data-analysis/reference/getting-started.md, etc.
  → Runs validator
  → Shows the structure
```

---

## Self-test checklist

After authoring or editing any skill, run this checklist:

1. **Decision tree test:** Follow each branch in SKILL.md. Does every path lead to a useful reference file?
2. **Link test:** Every file path mentioned in SKILL.md — does it exist on disk?
3. **Assertion test:** Every claim about the codebase (file paths, API signatures, line counts, defaults) — verify with `grep`/`ls`/`wc -l`. Do NOT trust your memory.
4. **Fresh-eyes test:** Read the skill as if you've never seen it. Are there gaps? Confusing parts?
5. **Regression test:** After fixing issues, re-run steps 1-4.

**Common errors this catches:**
- Fictional file paths (e.g., referencing `helmholtz*.f90` that doesn't exist)
- API signatures from a previous code version
- Default parameter values that changed
- Reference files that exist but aren't mentioned in SKILL.md
- Dead ends in the decision tree

## Troubleshooting

**"My skill doesn't appear in the catalog"**
→ Check: `library(action="info")`. Is the path in `init.json`'s library paths?
→ Check: frontmatter has required fields?
→ Run: `python3 .library/intrinsic/capabilities/library/scripts/validate.py <dir>`

**"The validator passes but the skill has wrong content"**
→ The validator only checks structure, not content. Use `/review` for content verification.

**"I published to .library_shared/ but it's not in the catalog"**
→ Refresh: `system({"action": "refresh"})`.
→ Check for name collisions: `grep -rh '^name:' .library/ ../.library_shared/ ~/.lingtai-tui/utilities/ 2>/dev/null`

**"My skill references files that exist but the validator says they're missing"**
→ Check the path format. The validator checks paths mentioned in SKILL.md relative to the skill directory.
→ Use `reference/` not `references/` (the validator looks for both but the convention is singular).
