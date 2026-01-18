# Beads Architecture Redesign Analysis

## Executive Summary

**Beads** is a distributed, git-backed issue tracker with ~273,000 lines of Go code across 762 files. While the core idea—a task tracker living inside Git—is elegant, the implementation has grown significantly complex. This document analyzes the current architecture, identifies simplification opportunities, and proposes alternative approaches.

---

## Part 1: Current State Analysis

### 1.1 Core Features Inventory

| Feature Category | Count | Complexity |
|-----------------|-------|------------|
| CLI Commands | 80+ | High |
| Issue Model Fields | 125+ | Very High |
| Storage Backends | 3 (SQLite, Dolt, Memory) | High |
| Migrations | 40 | Medium |
| Dependency Types | 7 | Medium |
| Status Types | 8 | Low |
| Issue Types | 16 | Medium |
| Sync Modes | 4 | Very High |

### 1.2 Architecture Layers

```
┌────────────────────────────────────────────────────────┐
│                    CLI Layer (80+ commands)            │
├────────────────────────────────────────────────────────┤
│                    RPC/Daemon Layer                    │
│              (Unix sockets, auto-start)                │
├────────────────────────────────────────────────────────┤
│                 Storage Abstraction                    │
│         (Interface + SQLite/Dolt/Memory)               │
├────────────────────────────────────────────────────────┤
│              Sync Layer (JSONL ↔ SQLite)              │
│    (Dirty tracking, incremental export, 3-way merge)  │
├────────────────────────────────────────────────────────┤
│                    Git Layer                           │
│     (Hooks, worktrees, sync branches, multi-repo)     │
└────────────────────────────────────────────────────────┘
```

### 1.3 Complexity Hotspots

1. **Dual-Layer Storage** (JSONL + SQLite)
   - 40 migrations for schema evolution
   - Dirty tracking for incremental export
   - Content hashing for deduplication
   - Sync state management

2. **Daemon Architecture**
   - Unix socket RPC server
   - Version mismatch detection
   - Auto-start/stop lifecycle
   - Fallback to direct mode

3. **Sync Mechanisms**
   - 4 different sync modes
   - 3-way merge with LWW + union strategies
   - Sync branch via git worktrees
   - Multi-repo federation

4. **Issue Model**
   - 125+ fields for every use case
   - HOP entity tracking (AI attribution)
   - Gates, slots, molecules, swarms
   - Compaction (semantic memory decay)

---

## Part 2: What Would I Do Differently

### 2.1 Features to Potentially Remove or Simplify

#### Tier 1: Remove Entirely (Niche/Overengineered)

| Feature | Lines (est.) | Reason |
|---------|--------------|--------|
| Dolt backend | ~3,000 | Alternative to standard Git versioning |
| Molecules/Swarms | ~5,000 | Complex orchestration for niche use |
| HOP entity tracking | ~2,000 | AI-specific attribution system |
| Gates/Slots | ~4,000 | Async coordination rarely needed |
| Compaction (AI summarization) | ~2,000 | Overly complex memory management |
| Formulas/Recipes | ~3,000 | Template system complexity |
| Multi-repo federation | ~4,000 | Most teams use single repo |
| Linear/Jira integration | ~3,000 | External tools, not core |

**Estimated savings: ~26,000 lines**

#### Tier 2: Simplify Significantly

| Feature | Current | Simplified |
|---------|---------|------------|
| Issue fields | 125+ | ~25 core fields |
| CLI commands | 80+ | ~20 essential |
| Dependency types | 7 | 2 (blocks, parent-child) |
| Status types | 8 | 4 (open, in_progress, blocked, closed) |
| Issue types | 16 | 5 (bug, feature, task, epic, chore) |
| Sync modes | 4 | 1 (simple export/import) |

#### Tier 3: Keep As-Is

- Core CRUD operations
- Basic dependency tracking
- Git integration (export/import)
- Labels and filtering
- Basic search
- Audit trail

### 2.2 Architecture Simplifications

#### Remove the Daemon Layer

The daemon adds significant complexity:
- RPC protocol design
- Version mismatch handling
- Auto-start/stop lifecycle
- Health monitoring
- Fallback mechanisms

**Alternative**: Direct file operations with file locking. Modern SSDs make SQLite fast enough for synchronous operations.

#### Eliminate Dual-Layer Storage

Current: SQLite (fast queries) + JSONL (git-friendly)

The sync between these layers causes:
- Dirty tracking complexity
- Potential inconsistency
- 40 migrations
- Import/export code paths

**Alternative**: Single source of truth (see Part 3).

---

## Part 3: Alternative Architecture Scenarios

### Scenario A: Pure JSONL (No Database)

```
.beads/
├── issues/
│   ├── bd-a1b2.json    # One file per issue
│   ├── bd-c3d4.json
│   └── ...
├── config.yaml
└── .gitignore
```

#### How It Works

- Each issue is a standalone JSON file
- Git handles versioning and sync
- Searching = `grep` or embedded search library
- Relationships via file references

#### Implementation

```go
type Issue struct {
    ID          string     `json:"id"`
    Title       string     `json:"title"`
    Description string     `json:"description"`
    Status      string     `json:"status"`
    Priority    int        `json:"priority"`
    Type        string     `json:"type"`
    Assignee    string     `json:"assignee,omitempty"`
    Labels      []string   `json:"labels,omitempty"`
    DependsOn   []string   `json:"depends_on,omitempty"`  // Just IDs
    ParentID    string     `json:"parent_id,omitempty"`
    CreatedAt   time.Time  `json:"created_at"`
    UpdatedAt   time.Time  `json:"updated_at"`
    ClosedAt    *time.Time `json:"closed_at,omitempty"`
}

// ~15 fields vs 125+
```

#### Advantages

| Aspect | Benefit |
|--------|---------|
| Simplicity | No database, no migrations, no sync |
| Git-native | Perfect diffs, blame, history |
| Mergeable | JSON files merge better than JSONL blob |
| Readable | Human-editable in any text editor |
| Portable | Copy files = copy database |
| Conflict resolution | Per-file, not whole-database |

#### Disadvantages

| Aspect | Drawback |
|--------|----------|
| Query speed | O(n) file reads for listing |
| No indexes | Can't efficiently filter by status |
| File proliferation | 1000 issues = 1000 files |
| No transactions | Race conditions possible |
| No foreign keys | Orphan references possible |

#### Mitigation Strategies

- **Speed**: Cache issue list in memory on startup
- **Indexes**: Build in-memory index on load
- **Transactions**: File locking with flock()
- **Integrity**: Validation on load

#### Best For

- Small to medium projects (< 500 issues)
- Teams wanting maximum simplicity
- Projects where git history is paramount
- Offline-first workflows

---

### Scenario B: Embedded Database (like DarkDB/BoltDB)

```
.beads/
├── beads.db         # Single embedded DB file (BoltDB/BadgerDB)
├── config.yaml
└── .gitignore       # Excludes beads.db
```

#### How It Works

- Use an embedded key-value store (BoltDB, BadgerDB, Pebble)
- Issues stored as serialized values
- B-tree indexes for fast queries
- Export to JSONL only for git sync

#### Implementation

```go
// Using BoltDB
type Store struct {
    db *bolt.DB
}

func (s *Store) CreateIssue(issue *Issue) error {
    return s.db.Update(func(tx *bolt.Tx) error {
        b := tx.Bucket([]byte("issues"))
        data, _ := json.Marshal(issue)
        return b.Put([]byte(issue.ID), data)
    })
}

func (s *Store) ListByStatus(status string) ([]*Issue, error) {
    // Use secondary index bucket
    return s.db.View(func(tx *bolt.Tx) error {
        idx := tx.Bucket([]byte("idx:status:" + status))
        // Iterate index, fetch issues
    })
}
```

#### Advantages

| Aspect | Benefit |
|--------|---------|
| Fast queries | B-tree indexes, O(log n) lookups |
| Single file | Easy backup, no WAL complexity |
| ACID | Full transaction support |
| No schema | Schema-less, no migrations |
| Embedded | No server, no daemon |

#### Disadvantages

| Aspect | Drawback |
|--------|----------|
| Binary format | Can't read in text editor |
| Git-unfriendly | Binary diffs meaningless |
| Still need sync | Export to JSONL for git |
| Limited querying | No SQL, must build indexes manually |

#### Best For

- Large projects (> 1000 issues)
- Need fast queries without SQLite complexity
- Okay with binary local storage
- Teams familiar with key-value patterns

---

### Scenario C: SQLite-Only with Git-Tracked DB

```
.beads/
├── beads.db         # SQLite database (TRACKED by git)
├── config.yaml
└── .gitignore       # Does NOT exclude beads.db
```

#### How It Works

- SQLite database is the source of truth
- Track the `.db` file directly in git
- Use `git-lfs` or accept binary diffs
- No JSONL layer at all

#### The Challenge

SQLite files don't merge well. Two users editing simultaneously creates conflicts.

#### Solution: Git-SQLite Merge Driver

```bash
# .gitattributes
*.db merge=sqlite-merge

# .git/config
[merge "sqlite-merge"]
    name = SQLite merge driver
    driver = bd merge-sqlite %O %A %B
```

The merge driver:
1. Extracts changes as SQL statements
2. Applies changes to base version
3. Detects conflicts at row level

#### Advantages

| Aspect | Benefit |
|--------|---------|
| Single source | No sync layer |
| Full SQL | Complex queries possible |
| Proven tech | SQLite is battle-tested |
| Tools | SQLite browsers, CLI |

#### Disadvantages

| Aspect | Drawback |
|--------|----------|
| Merge complexity | Custom merge driver needed |
| Binary in git | Large repo over time |
| WAL mode issues | WAL files complicate things |
| Schema migrations | Still needed |

#### Best For

- Teams okay with binary files in git
- Need full SQL query power
- Willing to maintain merge driver
- Single-writer workflows (CI, etc.)

---

### Scenario D: Hybrid Markdown + YAML Front Matter

```
.beads/
├── issues/
│   └── bd-a1b2.md
├── epics/
│   └── bd-epic1.md
└── config.yaml
```

#### File Format

```markdown
---
id: bd-a1b2
title: Fix login bug
status: open
priority: 1
type: bug
assignee: alice
labels: [auth, urgent]
depends_on: [bd-x9y8]
created_at: 2025-01-15T10:00:00Z
---

## Description

The login form fails when...

## Acceptance Criteria

- [ ] Form validates email
- [ ] Error messages are clear

## Notes

2025-01-16: Investigated, seems related to session handling.
```

#### Advantages

| Aspect | Benefit |
|--------|---------|
| Human-readable | Edit in any markdown editor |
| Rich content | Full markdown support |
| Git-perfect | Text diffs, blame, history |
| IDE support | Preview in VS Code, etc. |
| Checklists | Native checkbox support |

#### Disadvantages

| Aspect | Drawback |
|--------|----------|
| Parsing overhead | Need YAML front matter parser |
| Query speed | Must parse all files for list |
| Structure enforcement | YAML validation needed |
| Tooling | Need markdown-aware tools |

#### Best For

- Documentation-heavy workflows
- Teams using markdown extensively
- Projects wanting human-readable issues
- Integration with GitHub/GitLab wikis

---

### Scenario E: Git-Native with Refs (Like Git Notes)

```
# Issues stored as git objects, referenced via custom refs
.git/refs/beads/
├── bd-a1b2    # Points to blob containing issue JSON
├── bd-c3d4
└── ...
```

#### How It Works

- Issues are git blobs (content-addressed)
- Custom refs point to current versions
- History via git's native object model
- Sync = push/pull refs

```bash
# Create issue
echo '{"title":"Fix bug"}' | git hash-object -w --stdin
# Returns: a1b2c3d4...

# Create ref
git update-ref refs/beads/bd-a1b2 a1b2c3d4

# Push
git push origin 'refs/beads/*:refs/beads/*'
```

#### Advantages

| Aspect | Benefit |
|--------|---------|
| Native git | Uses git's infrastructure |
| Content-addressed | Automatic deduplication |
| Atomic | Ref updates are atomic |
| Distributed | Push/pull just works |
| No files | Working directory stays clean |

#### Disadvantages

| Aspect | Drawback |
|--------|----------|
| Obscure | Not visible in file system |
| Tooling | Need custom commands for everything |
| No IDE support | Can't edit in VS Code |
| Learning curve | Unfamiliar git internals |
| Hosting support | GitHub/GitLab may not show refs |

#### Best For

- Git power users
- Minimal working directory footprint
- Projects wanting true git-native storage
- Advanced teams comfortable with plumbing

---

## Part 4: Comparison Matrix

| Scenario | Complexity | Query Speed | Git-Friendly | Merge-Safe | Best Scale |
|----------|------------|-------------|--------------|------------|------------|
| A: Pure JSONL | Very Low | Slow | Excellent | Excellent | < 500 |
| B: Embedded DB | Low | Fast | Poor | N/A | > 1000 |
| C: SQLite+Git | Medium | Fast | Poor | Custom | Any |
| D: Markdown+YAML | Low | Slow | Excellent | Excellent | < 500 |
| E: Git Refs | Medium | Medium | Native | Good | Any |
| **Current** | **Very High** | **Fast** | **Good** | **Complex** | **Any** |

---

## Part 5: Recommended Approach

### For a Rewrite: Scenario A (Pure JSONL) + Lazy Indexing

This balances simplicity with usability:

```
.beads/
├── issues/
│   ├── bd-a1b2.json
│   └── ...
├── .index.json          # Optional: cached index
└── config.yaml
```

#### Core Design Principles

1. **Files are the database** - No separate sync layer
2. **Lazy indexing** - Build index on first query, cache to `.index.json`
3. **Git-first** - Every operation is a file operation
4. **Minimal model** - ~15 fields, not 125

#### Simplified Issue Model

```go
type Issue struct {
    // Identity
    ID        string `json:"id"`

    // Content
    Title       string `json:"title"`
    Description string `json:"description,omitempty"`

    // Workflow
    Status   Status `json:"status"`   // open|in_progress|blocked|closed
    Priority int    `json:"priority"` // 0-4
    Type     string `json:"type"`     // bug|feature|task|epic|chore

    // Assignment
    Assignee string `json:"assignee,omitempty"`

    // Organization
    Labels   []string `json:"labels,omitempty"`
    ParentID string   `json:"parent_id,omitempty"`
    BlockedBy []string `json:"blocked_by,omitempty"`

    // Timestamps
    CreatedAt time.Time  `json:"created_at"`
    UpdatedAt time.Time  `json:"updated_at"`
    ClosedAt  *time.Time `json:"closed_at,omitempty"`
}
```

#### Simplified Command Set

```
Core (10 commands):
  bd create <title>     # Create issue
  bd show <id>          # Show issue
  bd list               # List issues
  bd ready              # Show ready work
  bd update <id>        # Update issue
  bd close <id>         # Close issue
  bd reopen <id>        # Reopen issue
  bd delete <id>        # Delete issue
  bd search <query>     # Search issues
  bd init               # Initialize

Dependencies (3 commands):
  bd block <id> <blocker>    # Add blocker
  bd unblock <id> <blocker>  # Remove blocker
  bd tree <id>               # Show tree

Labels (2 commands):
  bd label <id> <label>      # Add label
  bd unlabel <id> <label>    # Remove label

Git (2 commands):
  bd sync                    # Export/import with git
  bd status                  # Show sync status

Total: ~17 commands vs 80+
```

#### Estimated Codebase Size

| Component | Lines (est.) |
|-----------|--------------|
| Types | 200 |
| Storage (file-based) | 500 |
| Index (in-memory) | 300 |
| CLI (17 commands) | 1,500 |
| Git integration | 300 |
| Utils | 200 |
| **Total** | **~3,000** |

vs current **273,000 lines** = **99% reduction**

---

## Part 6: Implementation Roadmap

### Phase 1: Core (Week 1)

- [ ] Issue type definition
- [ ] File-based storage (read/write JSON)
- [ ] `bd init`, `bd create`, `bd show`, `bd list`
- [ ] Basic filtering (--status, --priority)

### Phase 2: Workflow (Week 2)

- [ ] `bd update`, `bd close`, `bd reopen`, `bd delete`
- [ ] `bd ready` (find unblocked work)
- [ ] Labels support
- [ ] Basic search

### Phase 3: Dependencies (Week 3)

- [ ] `bd block`, `bd unblock`
- [ ] `bd tree` visualization
- [ ] Cycle detection
- [ ] Parent-child relationships

### Phase 4: Git Integration (Week 4)

- [ ] `bd sync` (stage + suggest commit)
- [ ] `bd status` (show pending changes)
- [ ] `.gitignore` template
- [ ] Basic conflict handling (show conflict markers)

### Phase 5: Polish

- [ ] JSON output (--json flag)
- [ ] Color output
- [ ] Tab completion
- [ ] Documentation

---

## Part 7: Conclusion

### The Core Insight

The current Beads implementation solves many problems elegantly but has accumulated significant complexity for edge cases that most users don't need:

- **Daemon** - For auto-sync, but file watching would suffice
- **Dolt backend** - For versioned queries, but git history exists
- **Molecules/Swarms** - For AI orchestration, but niche
- **Gates/Slots** - For async coordination, but rarely needed
- **125+ fields** - For every possible use case, but overwhelming

### The Recommendation

**Start fresh with Scenario A (Pure JSONL)** and add complexity only when proven necessary. The 99% reduction in code (~3,000 vs 273,000 lines) would yield:

1. **Easier maintenance** - One person can understand entire codebase
2. **Faster iteration** - Changes take hours, not days
3. **Better onboarding** - New contributors productive immediately
4. **Fewer bugs** - Less code = fewer hiding places
5. **Perfect git integration** - JSON files are git's native format

### What You'd Lose

- Sub-millisecond queries on large datasets
- Complex dependency analysis
- AI-specific features (HOP, compaction)
- Multi-repo federation
- Advanced sync modes

### What You'd Gain

- Simplicity
- Maintainability
- Git-perfect diffs
- Human-readable storage
- Easy debugging
- Portable (copy files = copy database)

---

## Appendix: Quick Reference

### Current Beads Stats

```
Total Go files:     762
Non-test files:     415
Test files:         334
Total lines:        273,240
SQLite storage:     34,922 lines
Migrations:         40
Commands:           80+
Issue fields:       125+
```

### Proposed Minimal Beads Stats

```
Total Go files:     ~20
Non-test files:     ~15
Test files:         ~5
Total lines:        ~3,000
Storage:            ~500 lines
Migrations:         0
Commands:           ~17
Issue fields:       ~15
```

---

*Generated: 2025-01-18*
*Branch: claude/analyze-redesign-architecture-sxraQ*
