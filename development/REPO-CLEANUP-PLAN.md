# Repository Cleanup Plan

**Date:** 2026-03-21  
**Goal:** Clean repo for release while preserving historical/development content

---

## Current State

- **179 markdown files** in repository
- **Evidence directory** with malicious package tarballs
- **Development artifacts** scattered throughout
- **Multiple handoff/phase documents** from development

---

## Proposed Structure

### Keep in Main Repo (glassworks)

```
glassworks/
├── README.md                    # Main user documentation
├── LICENSE
├── Cargo.toml
├── glassware-core/
│   ├── README.md               # Core library docs
│   └── src/
├── glassware-cli/
│   └── README.md               # CLI tool docs
├── glassware-orchestrator/
│   └── README.md               # Orchestrator docs
├── harness/
│   ├── README.md               # Python harness docs
│   ├── core/
│   │   └── README.md
│   └── reports/
│       └── THREAT-MODEL-VERIFICATION.md  # Key verification report
├── docs/
│   ├── USER-GUIDE.md           # User-facing documentation
│   ├── WORKFLOW-GUIDE.md       # Workflow documentation
│   ├── CAMPAIGN-QUICKSTART.md  # Quick start guide
│   └── BENCHMARK-RUST-VS-PYTHON.md  # Performance benchmarks
└── FINAL-COMPLETION-REPORT.md  # Project summary
```

**Total: ~10-15 essential .md files**

---

### Archive to glassworks-archive Repo

Create new repo: `samgrowls/glassworks-archive`

#### Directory Structure

```
glassworks-archive/
├── development/
│   ├── handoffs/
│   │   ├── HANDOFF.md
│   │   ├── HANDOFF-WORKFLOW.md
│   │   └── PHASE-*-HANDOFF.md
│   ├── plans/
│   │   ├── GLASSWORM-INTEGRATION-PLAN-V0.9.md
│   │   ├── GLASSWORM-INTEGRATION-PLAN-V0.9-REVISED.md
│   │   └── GLASSWORM-INTEL-INTEGRATION-PLAN.md
│   └── phase-reports/
│       ├── PHASE0-COMPLETION-REPORT.md
│       ├── PHASE1-COMPLETION-REPORT.md
│       └── FINAL-COMPLETION-REPORT.md
│
├── intelligence/
│   ├── INTEL.md
│   ├── INTEL2.md
│   ├── INTEL3.md
│   ├── GLASSWORM-EXECUTIVE-SUMMARY.md
│   └── intelligence-synthesis.md
│
├── harness-development/
│   ├── AGENT-TARGETS.md
│   ├── MALICIOUS-HUNTING-STRATEGY.md
│   ├── PHASE5-QA-PLAN.md
│   ├── PHASE5-QA-RESULTS.md
│   ├── CONCURRENT-SCAN-GUIDE.md
│   └── GITHUB-SCANNING-WORKFLOW.md
│
├── harness-reports/
│   # All files from harness/reports/ (100+ files)
│   ├── 30K-SCAN-DESIGN.md
│   ├── ANALYSIS-*.md
│   ├── CODEREVIEW_*.md
│   ├── FALSE-POSITIVE-FIXES.md
│   ├── WAVE1-PRELIMINARY-RESULTS.md
│   └── ...
│
├── benchmarks/
│   └── harness/benchmarks/*.md
│
├── architecture/
│   ├── docs/archive/*.md (20+ architecture docs)
│   ├── DOCUMENTATION-CATALOG.md
│   └── GLASSWORM-INTEGRATION-PLAN-*.md
│
└── evidence/
    └── harness/data/evidence/*.tgz (malicious package tarballs)
```

---

## Migration Steps

### Step 1: Create Archive Repo

```bash
# Create new repo on GitHub
# gh repo create samgrowls/glassworks-archive --private

# Clone it
cd /path/to/repos
git clone git@github.com:samgrowls/glassworks-archive.git
cd glassworks-archive
```

### Step 2: Move Files to Archive

```bash
# From glassworks repo
cd /path/to/glassworks

# Create archive structure
mkdir -p ../glassworks-archive/{development/handoffs,development/plans,development/phase-reports}
mkdir -p ../glassworks-archive/intelligence
mkdir -p ../glassworks-archive/harness-development
mkdir -p ../glassworks-archive/harness-reports
mkdir -p ../glassworks-archive/benchmarks
mkdir -p ../glassworks-archive/architecture
mkdir -p ../glassworks-archive/evidence

# Move handoffs
mv HANDOFF.md HANDOFF-WORKFLOW.md ../glassworks-archive/development/handoffs/

# Move plans
mv GLASSWORM-INTEGRATION-PLAN*.md GLASSWORM-INTEL-INTEGRATION-PLAN.md ../glassworks-archive/development/plans/

# Move phase reports
mv PHASE*-COMPLETION-REPORT.md FINAL-COMPLETION-REPORT.md ../glassworks-archive/development/phase-reports/

# Move intelligence
mv INTEL*.md GLASSWORM-EXECUTIVE-SUMMARY.md intelligence-synthesis.md ../glassworks-archive/intelligence/

# Move harness development docs
mv harness/AGENT-TARGETS.md harness/MALICIOUS-HUNTING-STRATEGY.md \
   harness/PHASE5-*.md harness/CONCURRENT-SCAN-GUIDE.md \
   harness/GITHUB-SCANNING-WORKFLOW.md ../glassworks-archive/harness-development/

# Move all harness reports
mv harness/reports/*.md ../glassworks-archive/harness-reports/

# Move benchmarks
mv harness/benchmarks/*.md ../glassworks-archive/benchmarks/

# Move architecture docs
mv docs/archive/*.md DOCUMENTATION-CATALOG.md ../glassworks-archive/architecture/

# Move evidence (malicious packages)
mv harness/data/evidence/*.tgz ../glassworks-archive/evidence/

# Keep evidence directory structure but empty
mkdir -p harness/data/evidence/.gitkeep
```

### Step 3: Update Main Repo

```bash
# Remove CURRENT-STATUS (stale)
rm CURRENT-STATUS-AND-NEXT-STEPS.md

# Remove RELEASE notes (use GitHub releases instead)
rm RELEASE*.md

# Update README.md to reference archive repo
# Add section: "Development History" → link to glassworks-archive
```

### Step 4: Commit and Push

```bash
# In glassworks repo
git add -A
git commit -m "chore: Clean repository for release

- Move development artifacts to glassworks-archive repo
- Keep only user-facing documentation
- Remove stale status documents
- Evidence moved to private archive repo

Archive repo: https://github.com/samgrowls/glassworks-archive"

git push origin main

# In archive repo
git add -A
git commit -m "Initial archive: Development artifacts from glassworks

Contains:
- Handoff documents
- Integration plans
- Phase reports
- Intelligence documents
- Harness development docs
- Scan reports (100+ files)
- Benchmarks
- Architecture docs
- Evidence (malicious package tarballs)"

git push origin main
```

---

## File Categories

### Essential (Keep in Main Repo)

| File | Purpose |
|------|---------|
| README.md | Main documentation |
| docs/USER-GUIDE.md | User documentation |
| docs/WORKFLOW-GUIDE.md | Workflow documentation |
| docs/CAMPAIGN-QUICKSTART.md | Quick start guide |
| docs/BENCHMARK-RUST-VS-PYTHON.md | Performance benchmarks |
| harness/core/README.md | Python harness docs |
| harness/README.md | Harness overview |
| glassware-*/README.md | Component docs |
| FINAL-COMPLETION-REPORT.md | Project summary |
| harness/reports/THREAT-MODEL-VERIFICATION.md | Verification report |
| harness/reports/FALSE-POSITIVE-FIXES.md | FP fix documentation |

### Archive (Move to glassworks-archive)

| Category | Files | Reason |
|----------|-------|--------|
| **Handoffs** | 5+ files | Development artifacts |
| **Plans** | 3+ files | Superseded by implementation |
| **Phase Reports** | 10+ files | Historical records |
| **Intelligence** | 5+ files | Sensitive threat intel |
| **Harness Dev** | 10+ files | Development process |
| **Harness Reports** | 100+ files | Scan results, analysis |
| **Benchmarks** | 5+ files | Development benchmarks |
| **Architecture** | 20+ files | Design docs (superseded) |
| **Evidence** | 4+ .tgz files | Malicious packages (sensitive) |

---

## Benefits

### Main Repo (glassworks)
- ✅ Clean, professional appearance
- ✅ Easy to navigate for users
- ✅ Focused on current functionality
- ✅ No sensitive evidence files
- ✅ Clear documentation hierarchy

### Archive Repo (glassworks-archive)
- ✅ Preserves all development history
- ✅ Private (if desired) for sensitive evidence
- ✅ Searchable for future reference
- ✅ Doesn't clutter main repo
- ✅ Can be referenced when needed

---

## Post-Cleanup TODO

1. **Update README.md** - Add archive repo reference
2. **Create GitHub Releases** - Use GitHub releases instead of RELEASE*.md
3. **Update docs/USER-GUIDE.md** - Ensure it's comprehensive
4. **Add CONTRIBUTING.md** - Contribution guidelines
5. **Add SECURITY.md** - Security policy for reporting vulnerabilities

---

## Timeline

| Step | Estimated Time |
|------|---------------|
| Create archive repo | 5 min |
| Move files | 15 min |
| Update main repo | 10 min |
| Commit and push both | 5 min |
| Update README.md | 15 min |
| **Total** | **~50 min** |

---

**Ready to execute when approved.**
