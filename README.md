# MyAI - AI Workstation for Android

**Package:** `gg.dev`
**Creator:** Ahmed (gg - Gaming Godfather)
**Philosophy:** Legends only, never trends
**Status:** 🚀 Phase 1 Planning Complete - Ready to Build

---

## What is MyAI?

**MyAI is an AI Workstation** - not just an IDE. It's a complete development environment powered by **ggdev-agent** (THE BIG BOSS), a senior developer-level AI agent built with Koog.ai.

### The Vision: AI Workstation with Protocol System

MyAI brings **ggdev-agent's Workstation Protocol** to Android - ensuring no agent ever misses a working-session, with complete context preservation across all development tasks.

**Inspired by ggdev-agents Protocol v1** (100% Bash, Termux + Arch Linux):
- ✅ working-session.md (single source of truth)
- ✅ WHY gates validation (PURPOSE → CONTEXT → EXECUTION)
- ✅ Session hand-over and archival
- ✅ Multi-agent coordination

**MyAI implements similar/better protocol in Kotlin/Koog.ai:**
- Pure Kotlin AI agent (senior developer level)
- Advanced protocol system for context preservation
- Development Lab quality gates
- IDE features as supporting tools

### Phase 1 Focus: IDE Foundation

While the ultimate vision is a full **AI Workstation**, Phase 1 focuses on building the **IDE foundation** - the essential tools ggdev-agent needs to work effectively:
- Code editor with syntax highlighting
- Terminal emulator for Termux access
- File management and project navigation
- Build system integration
- Git version control

**Then** we integrate the advanced protocol system that makes it a true workstation.

### The Boss Architecture

```
ggdev-agent (THE BOSS)
  ├── Pure Kotlin AI (Koog.ai framework)
  ├── Lives in MyAI Android app
  ├── Senior developer level
  └── Commands everything below
      ↓
ggdev-agents (Toolbox)
  ├── Bash scripts in Termux
  ├── Installs CLI agents (claude, gemini, etc.)
  └── Managed BY ggdev-agent
      ↓
CLI Agents (claude-code, gemini-cli, etc.)
  └── Used when ggdev-agent needs them
```

---

## Project Structure

```
MyAI/
├── app/                        # Android app (gg.dev package)
│   └── src/main/kotlin/gg/dev/
│       ├── agent/              # 🧠 Agent layer - THE BOSS + all tools
│       │   ├── ggdev/          # ggdev-agent (THE BOSS)
│       │   └── tools/          # 🔧 ALL file tools (centralized, NOT scattered)
│       │       ├── FileSystemTools.kt
│       │       └── file/       # filter, model, parsing, patch, render
│       ├── ui/                 # Jetpack Compose UI
│       ├── domain/             # Business logic (NO file tools)
│       ├── data/               # Data layer (NO file tools)
│       └── di/                 # Dependency injection
│
├── ggdev-agents/               # Termux backend (CLI toolbox)
│   └── packages/ggdev-agents/  # Bash-based agent installer
│
├── docs/                       # 📚 All documentation
│   ├── architecture/           # Architecture blueprints
│   │   ├── MYAI_ARCHITECTURE.md
│   │   └── archive/
│   ├── planning/               # Implementation plans
│   │   ├── MASTER_PLAN.md
│   │   ├── PLANNING_SUMMARY.md
│   │   ├── WEEK_01_PLAN.md
│   │   ├── WEEK_02_PLAN.md
│   │   ├── WEEK_03_PLAN.md
│   │   ├── WEEK_04_PLAN.md
│   │   └── archive/
│   ├── tests/                  # Test documentation
│   └── notes/                  # Development notes
│
├── archive/                    # Old/obsolete files
│
├── build.gradle.kts            # Root build configuration
├── settings.gradle.kts         # Gradle settings
└── README.md                   # This file
```

---

## Quick Start

### Documentation Navigation

**📖 Start Here:**
1. [PLANNING_SUMMARY.md](docs/planning/PLANNING_SUMMARY.md) - Overview of all planning
2. [MYAI_ARCHITECTURE.md](docs/architecture/MYAI_ARCHITECTURE.md) - Complete architecture
3. [MASTER_PLAN.md](docs/planning/MASTER_PLAN.md) - 4-week roadmap

**🗓️ Weekly Plans:**
- [Week 1](docs/planning/WEEK_01_PLAN.md) - IPC Bridge Foundation
- [Week 2](docs/planning/WEEK_02_PLAN.md) - Toolbox Integration
- [Week 3](docs/planning/WEEK_03_PLAN.md) - Development Lab
- [Week 4](docs/planning/WEEK_04_PLAN.md) - Workstation Protocol

### Building the Project

```bash
# Build Android app
./gradlew build

# Run tests
./gradlew test

# Install on device
./gradlew installDebug
```

---

## Why MyAI's Structure is Clean

**The Problem with Scattered Tools:**
Many projects scatter file tools across domain, data, and UI layers. This creates:
- ❌ Hard to find where tools are
- ❌ Code duplication across layers
- ❌ Tight coupling between layers
- ❌ Difficult testing and maintenance

**MyAI's Solution: Centralized Tools**
- ✅ **ALL file tools in ONE place:** `gg.dev.agent.tools.file.*`
- ✅ **Domain layer:** Pure business logic, NO file operations
- ✅ **Data layer:** Pure data access, NO file parsing
- ✅ **UI layer:** Pure presentation, NO tool logic
- ✅ **Agent layer:** Contains ggdev-agent + all tools it needs

**Result:** Clean separation of concerns, easy to find anything, no code duplication.

---

## The Core Concepts

### ggdev-agent (THE BOSS)

**What:** Pure Kotlin AI agent powered by Koog.ai
**Where:** Lives in MyAI Android app (gg.dev package)
**Level:** Senior developer
**Role:** Commands all other agents and tools

**Key Features:**
- File operations (read, write, edit, analyze, patch)
- Project planning and architecture
- Code generation and refactoring
- Coordinates CLI agents when needed
- Tests everything in Development Lab
- Follows Workstation Protocol

### ggdev-agents (Toolbox)

**What:** Bash-based CLI agent installer
**Where:** Termux environment
**Role:** Install and manage CLI agents
**Managed By:** ggdev-agent (the boss)

**Supported Agents:**
- claude-code (Anthropic)
- gemini-cli (Google)
- auggie (Augment Code)
- forge (ForgeCode)
- qodo (Qodo)
- qwen-code (Alibaba)

### Development Lab

**Purpose:** Quality gate for all ggdev-agent features

**Checks:**
- 🛡️ Safety: Prevents harmful operations
- 📋 Protocol: Validates Workstation Protocol compliance
- ✨ Quality: Enforces gg's standards

**Flow:**
```
Feature Idea → Lab Test → Pass ✅ → Production
                       → Fail ❌ → Refine & Retry
```

### Workstation Protocol

**Purpose:** Coordination system for multi-agent collaboration

**Key Files:**
- `working-session.md` - Current session state
- `agents-hand-over/sessions/` - Session archives

**Protocol Steps:**
1. Read previous session
2. Update with current work
3. Document in HAND_OVER section
4. Archive session
5. Next agent continues

---

## Phase 1: The Foundation (4 Weeks)

### Week 1: IPC Bridge
**Goal:** MyAI app can communicate with Termux
**Deliverable:** Execute `ggdev-agents verify` from MyAI

### Week 2: Toolbox Integration
**Goal:** ggdev-agent commands ggdev-agents toolbox
**Deliverable:** Install CLI agents from MyAI UI

### Week 3: Development Lab
**Goal:** Quality gate operational
**Deliverable:** Features tested before production

### Week 4: Workstation Protocol
**Goal:** Protocol compliance
**Deliverable:** Session management working

---

## Technology Stack

### Android App
- **Language:** Kotlin 2.2.0
- **UI:** Jetpack Compose (Material 3)
- **Architecture:** Clean Architecture (MVVM)
- **AI Framework:** Koog.ai
- **DI:** Koin
- **Min SDK:** 26 (Android 8.0)
- **Target SDK:** 34 (Android 14)

### Termux Backend
- **Shell:** Bash 4.0+
- **Package Manager:** npm (for AI agents)
- **Tools:** git, gradle, node, python

---

## Philosophy

### "Legends Only, Never Trends"
✅ Build complete solutions, not MVP hacks
✅ Focus on lasting impact, not buzzwords
✅ Production-ready from day one

### "Respect Simplicity"
✅ No ugly complexity when simple works
✅ Clear architecture and separation of concerns
✅ Debuggable and maintainable

### "Complete Solutions, Not Temporary Fixes"
✅ Proper error handling from day 1
✅ Development Lab ensures quality
✅ Comprehensive testing
✅ Documentation from the start

### "Offline-First, Privacy-Focused"
✅ All execution local (no cloud dependencies)
✅ User owns all data
✅ No telemetry, no tracking, no ads

---

## The Workstation Protocol (Inspired by ggdev-agents)

MyAI's protocol system is inspired by **ggdev-agents Protocol v1** - a battle-tested Bash-based system that prevents context loss in multi-agent collaboration.

### ggdev-agents Protocol Features (Already Working in Termux):

**Core Workflow:**
```bash
pre-start → start-work → gates → hand-over → work-over
```

**Key Components:**
- `working-session.md` - Single source of truth for current work
- WHY gates v4 - Validate reasoning (PURPOSE → CONTEXT → EXECUTION)
- Session archival - Complete history in `agents-hand-over/sessions/`
- Multi-agent support - Concurrent sessions without conflicts
- File locking - Prevents agents from stepping on each other

**Status:** Protocol v1 almost finished, v2 roadmap in progress

### MyAI's Protocol Implementation (Coming in Phase 2+):

**ggdev-agent (Kotlin/Koog.ai) will implement similar/better:**
- Working session management (Koog.ai memory features)
- WHY gates validation (integrated with Development Lab)
- Session hand-over (coordinate with CLI agents via ggdev-agents)
- Quality gates (Development Lab checks)
- Context preservation (never lose work between sessions)

**Why This Matters:**
- No more "what did the previous agent do?"
- No more lost context when switching tasks
- Every decision is reasoned and documented
- Quality gates prevent bad changes from going live
- Complete audit trail of all development work

**See also:**
- [ggdev-agents/AGENT_START_HERE.md](ggdev-agents/AGENT_START_HERE.md) - Protocol entry point
- [ggdev-agents/PROTOCOL_V2_ROADMAP.md](ggdev-agents/PROTOCOL_V2_ROADMAP.md) - Multi-agent roadmap
- [ggdev-agents/SINGLE_AGENT_OPTIMIZATION_PLAN.md](ggdev-agents/SINGLE_AGENT_OPTIMIZATION_PLAN.md) - UX improvements

---

## Current Status

### ✅ Completed
- Clean Architecture foundation
- Koog.ai agent integration
- File operations tools
- Jetpack Compose UI
- Comprehensive planning (Weeks 1-4)

### 🚀 Ready to Build
- Week 1: IPC Bridge implementation
- Detailed daily breakdown available
- All planning documents created

### 📋 Next Steps
1. Review [PLANNING_SUMMARY.md](docs/planning/PLANNING_SUMMARY.md)
2. Read [WEEK_01_PLAN.md](docs/planning/WEEK_01_PLAN.md)
3. Start implementation

---

## Contributing

This is gg's legendary project. When contributing:

1. **Read the WHY** - Understand PURPOSE, CONTEXT, EXECUTION
2. **Test in Lab** - All features go through Development Lab
3. **Follow Protocol** - Use Workstation Protocol for sessions
4. **Respect Standards** - gg's quality standards apply
5. **Document Everything** - Code comments, session notes, architecture updates

---

## Contact & Support

**Creator:** Ahmed (gg - Gaming Godfather)
**Philosophy:** Legends only, never trends
**Workstation:** `ggdev-agent` protocol

---

## License

[To be determined]

---

**This isn't just an IDE.**
**This is gg planting legend seeds in millions of developers.**
**This is MyAI.** 🌱⚡

---

*Last Updated: December 22, 2025*
*Status: Phase 1 Planning Complete - Week 1 Ready*


# MyAI
