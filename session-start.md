---
name: session-start
description: Universal session onboarding for any project - loads memory, scans context, identifies project type
whenToUse: Start of any new session in any working folder to establish full context efficiently
---

# Universal Session Start

**Purpose:** Efficiently onboard into ANY project session without guessing, confusion, or workflow violations.

## Execution Steps

### 1. Memory System Check
```bash
# Check if project-specific memory exists
if [ -d "/Users/eugeneli/.claude/projects/$(pwd | sed 's/\//-/g')/memory" ]; then
  echo "✓ Project memory found"
  cat "/Users/eugeneli/.claude/projects/$(pwd | sed 's/\//-/g')/memory/MEMORY.md"
fi
```

Read ALL memory files listed in MEMORY.md index.

### 2. Project Documentation Discovery
```bash
# Check for CLAUDE.md (project-specific instructions)
if [ -f "CLAUDE.md" ]; then
  echo "✓ CLAUDE.md found - READ THIS FIRST"
fi

# Check for Document/ folder (SDLC docs)
if [ -d "Document" ]; then
  ls -1 Document/*.md 2>/dev/null | grep -E "^Document/[0-9]+"
fi

# Check for README
if [ -f "README.md" ]; then
  echo "✓ README.md found"
fi
```

**Action:** If `CLAUDE.md` exists, READ IT IMMEDIATELY before proceeding.

### 3. Repository State Scan
```bash
# Git status
git status --short 2>/dev/null
git log --oneline -3 2>/dev/null

# Current branch
git branch --show-current 2>/dev/null
```

### 4. Project Type Detection
```bash
# Detect project type by files present
if [ -f "package.json" ]; then
  echo "Type: Node.js/JavaScript"
  cat package.json | grep -E '"name"|"version"|"scripts"' | head -10
fi

if [ -f "pyproject.toml" ] || [ -f "requirements.txt" ]; then
  echo "Type: Python"
fi

if [ -f "Cargo.toml" ]; then
  echo "Type: Rust"
fi

if [ -f "go.mod" ]; then
  echo "Type: Go"
fi

if [ -f "docker-compose.yml" ] || [ -f "Dockerfile" ]; then
  echo "✓ Docker deployment present"
fi
```

### 5. Architecture Quick Scan
```bash
# Project structure (2 levels deep)
tree -L 2 -I 'node_modules|.git|__pycache__|dist|build' 2>/dev/null || \
  find . -maxdepth 2 -type d ! -path "*/node_modules/*" ! -path "*/.git/*" | head -20
```

### 6. Configuration Files Inventory
```bash
# List key config files
ls -1 .env* .claude/* *.config.* *.json 2>/dev/null | grep -v node_modules
```

## Output Format

Generate a compact briefing:

```markdown
## Session Ready ✓

**Working Directory:** [path]
**Project Type:** [detected type]
**Git Branch:** [branch] | [commit hash - message]

**Memory Loaded:**
- [X] Project memory: [N files]
- [X] CLAUDE.md: [EXISTS/NOT FOUND]
- [X] Documentation: [Document/ or README or NONE]

**Current State:**
- Uncommitted changes: [count files or CLEAN]
- Last commit: [timestamp]

**Architecture:**
[Brief 3-5 line summary based on file structure]

**Critical Rules Found:**
[List any rules from memory - deployment workflows, doc structure, etc.]

**Next Step:**
- If CLAUDE.md exists: "Project-specific guide loaded. Ready to follow established patterns."
- If no CLAUDE.md: "No project guide found. Working from general context."
```

## When to Use

**Invoke at session start:**
```
User: /session-start
```

**Or automatically if configured as hook in settings.json**

## Notes

- This skill is **project-agnostic** - works for ANY codebase
- If `CLAUDE.md` exists, it takes priority over generic assumptions
- Memory files provide user preferences and established workflows
- Git status shows current work state
- File structure detection prevents wrong assumptions about project type
