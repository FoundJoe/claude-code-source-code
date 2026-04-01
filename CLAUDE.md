# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the decompiled source code of Claude Code v2.1.88, extracted from the npm package `@anthropic-ai/claude-code`. It's a TypeScript codebase (~1,884 files, 512K LOC) that implements an AI agent harness with tools, permissions, sub-agents, and MCP integration.

**Important**: This source is for research and analysis only. It cannot be directly compiled without Bun's compile-time intrinsics and internal build configuration.

## Build Commands

```bash
# Install dependencies
npm install

# Type check (requires prepare-src first)
npm run check

# Build (best-effort with esbuild)
npm run build

# Run the pre-built CLI
node cli.js --version
node cli.js -p "Hello Claude"
```

**Note**: The build process uses esbuild as a fallback since the original uses Bun's bundler with compile-time `feature()` intrinsics. The build script transforms `feature('X')` → `false` and `MACRO.VERSION` → `'2.1.88'`, but 108 feature-gated modules are missing from the published source.

## Architecture

### Core Entry Points

- `src/entrypoints/cli.tsx` - CLI entry point, handles version/help/daemon commands
- `src/main.tsx` - REPL bootstrap (4,683 lines), interactive mode
- `src/QueryEngine.ts` - Headless query lifecycle engine for SDK usage
- `src/query.ts` - Main agent loop (785KB, largest file)

### Key Modules

**Agent Loop**: `query.ts` contains the core while-loop that calls Claude API, checks `stop_reason`, executes tools, and appends results.

**Tool System**:
- `Tool.ts` - Tool interface and `buildTool()` factory
- `tools.ts` - Tool registry with 40+ built-in tools
- `tools/` - Individual tool implementations (Bash, FileRead, FileEdit, Glob, Grep, WebFetch, Agent, etc.)

**State Management**:
- `state/AppStateStore.ts` - Zustand-like store for permissions, file history, attribution
- `state/AppState.tsx` - React context provider

**Services**:
- `services/api/claude.ts` - Streaming Claude API client
- `services/compact/` - Context compression (autoCompact, snipCompact, contextCollapse)
- `services/mcp/` - MCP protocol connection management
- `services/tools/StreamingToolExecutor.ts` - Parallel tool execution

**Bridge Layer**: `bridge/` handles Claude Desktop/Web integration via HTTP sessions with JWT auth.

**Sub-Agents**: `tasks/` contains LocalAgentTask, RemoteAgentTask, InProcessTeammateTask for multi-agent coordination.

### Missing Modules (108 total)

These modules are referenced but not included in the npm package (dead-code-eliminated via Bun's `feature()` gates):

- Internal infrastructure: `daemon/`, `proactive/`, `contextCollapse/`, `skillSearch/`, `coordinator/`, `assistant/`
- Feature-gated tools: REPLTool, SnipTool, SleepTool, MonitorTool, WorkflowTool, WebBrowserTool
- Internal prompts: `yolo-classifier-prompts/`, `verify/`

These exist only in Anthropic's internal monorepo and cannot be recovered.

## Code Patterns

**Feature Flags**: `feature('FLAG_NAME')` is a Bun compile-time intrinsic that returns true/false and enables dead code elimination. In this source, all feature() calls resolve to false.

**Branded Types**: Uses TypeScript branded types (e.g., `SystemPrompt`, `asSystemPrompt()`) to prevent string/array confusion.

**AsyncGenerator Streaming**: Full-chain streaming from API to consumer using AsyncGenerator pattern.

**Discriminated Unions**: Message types use discriminated unions for type-safe handling.

**Tool Lifecycle**: Every tool implements `validateInput()`, `checkPermissions()`, and `call()`.

## Development Notes

- The codebase uses React/Ink for terminal UI rendering
- Permission system has three layers: hooks → rules → interactive prompts → tool-specific checks
- Context management uses a three-layer compression strategy to stay within token limits
- Session persistence uses append-only JSONL logs in `~/.claude/projects/<hash>/sessions/`
- MCP servers connect via stdio/sse/http/ws/sdk transports

## Analysis Focus Areas

When analyzing this code:

1. **Agent Loop**: Start with `query.ts` to understand the core message → API → tool execution cycle
2. **Tool System**: Review `Tool.ts` and `tools/` to see how tools are defined and executed
3. **Permission Flow**: Trace through `utils/permissions/` and `hooks/toolPermission/`
4. **Telemetry**: Check `services/analytics/` and `utils/telemetry/` for data collection
5. **Feature Gates**: Search for `feature('` to identify gated functionality
6. **Internal vs External**: Look for `process.env.USER_TYPE === 'ant'` for Anthropic-internal code paths

## Important Constraints

- Do not attempt to "fix" or "improve" this code - it's for analysis only
- Missing modules cannot be reconstructed - they were never published
- Build artifacts require Bun's compile-time features that esbuild cannot fully replicate
- This is copyrighted Anthropic intellectual property for research purposes only
