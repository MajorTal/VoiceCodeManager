# VoiceCodeManager - Project Plan

> Working title - open to renaming

## Vision

Voice-controlled interface for AI coding assistants (Claude Code, Codex, Cursor). The system calls developers when their coding agents need approval or input, allowing them to manage their AI assistants via natural voice conversation from anywhere.

## Core Concept

- Coding agents (Claude Code, etc.) hook into their permission systems
- When blocked on approval, the hub initiates a voice call to the developer
- Developer responds naturally ("yeah go ahead", "wait, what file is that?")
- Voice LLM translates natural language back to text-based interface commands
- Developer can be AFK (away from keyboard) and still manage their agents

## Architecture

### High-Level Design

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Coding Agents  │────▶│   Central Hub   │────▶│ Voice/Text      │
│  (Claude Code)  │◀────│  (Orchestrator) │◀────│ Channels        │
└─────────────────┘     └─────────────────┘     └─────────────────┘
        │                       │                       │
   CLI Hooks              State Mgmt              LiveKit/Telegram
   (PreToolUse)           Session Mgmt            (modular)
```

### Hub Design: Modular Monolith

Single Python process with cleanly separated modules:
- **Agent Manager**: Handles connections from coding agents
- **Session Manager**: Tracks active sessions, pending approvals, conversation state
- **Channel Manager**: Routes to appropriate voice/text channel
- **LLM Bridge**: Interfaces with LiveKit's AI pipeline for voice understanding

### Integration Points

**Coding Agents → Hub:**
- CLI hooks/plugins that integrate with each agent's hook system
- For Claude Code: Use official hooks API (PreToolUse, PostToolUse, etc.)
- Hooks intercept permission requests and route to hub

**Hub → Channels:**
- Modular channel adapters
- Voice: LiveKit (primary), with phone/WhatsApp/VoIP as future plugins
- Text: Telegram (MVP), Slack/others as plugins

## MVP Scope (Weekend Hack)

### In Scope
- **Coding Agent**: Claude Code only
- **Voice Channel**: LiveKit (console mode = voice with console UI)
- **Text Channel**: Telegram for fallback notifications
- **Deployment**: Local machine alongside coding agents
- **LLM**: User's realtime voice API key (OpenAI, xAI, or Google Gemini)

### Out of Scope for MVP
- Phone/PSTN integration
- WhatsApp, Slack
- Cursor, Codex support
- Visual companion app (code/diff display)
- Auto-approve policies/rules
- Cloud deployment

## Technical Decisions

### Tech Stack
- **Language**: Python
- **Framework**: FastAPI + asyncio
- **Voice**: LiveKit Agents SDK (handles realtime voice LLM)
- **Realtime LLM**: BYOK - OpenAI Realtime, xAI, or Google Gemini

### Voice LLM Role
The voice LLM acts as a **translation layer** between:
- Natural spoken language from the user
- Text-based interface of Claude Code

It can see everything Claude Code shows to the user and translates voice responses into appropriate actions.

### Claude Code Integration
Hook into all available hooks:
- PreToolUse / PostToolUse - for permission interception
- Other hooks as applicable
- If Claude Code has an API, use that; otherwise, inject input to terminal

### Multi-Project Handling
- Multiple chat threads (one per project in text channels)
- Single voice call that allows switching between projects
- Agent identifies itself: "This is the auth-service project..."

### Handling Long Output
- Automatic summarization by the voice LLM
- Creates voice-friendly summaries of long explanations/diffs
- Full details available via visual companion (future)

## User Experience

### Trigger: Agent Calls You
1. Agent hits a permission request (e.g., "run npm install")
2. Hub receives the request via hook
3. Hub initiates LiveKit voice call
4. Greeting: Minimal info - "Project X needs approval to run a command"
5. User can ask for more details naturally

### Voice Interaction
- **Natural language**: "yeah that's fine", "hold on, what's in that file?"
- No strict command grammar required
- LLM interprets intent and translates to actions

### No Answer Fallback
- If voice call not answered within timeout
- Fall back to text notification (Telegram)
- Text channel supports rich interactive chat (not just buttons)

### AFK Mode
- **Manual toggle only** - user sets available/away status
- When AFK: calls come through
- When at keyboard: can use text channels instead
- No auto-detection (keeps it simple)

### Concurrency
- Multiple parallel agent sessions supported
- Can have several agents waiting/active simultaneously
- Single voice call, switch between with voice commands

## Security

### Authentication
- Trust caller ID/phone number
- Registered number = authenticated user
- Simple for MVP, can add PIN/biometrics later

### Sensitive Data
- **Automatic redaction** of secrets, API keys, passwords
- Detected and masked before being spoken
- Pattern-based detection for common secret formats

### Data Handling
- Conversation logs: Optional cloud sync
- User chooses what's logged and retention period
- Local-only option available

## Deployment Options

All options supported (future):
1. **Local machine**: Runs alongside coding agents (MVP)
2. **Self-hosted server/VPS**: User deploys to their infrastructure
3. **Managed cloud**: We host, user connects

For MVP: Focus on local machine deployment only.

## Business Model

### Approach
- **Fully open source** (MIT or Apache license)
- **BYOK (Bring Your Own Key)**: Users provide their own realtime voice LLM keys
- Keeps costs transparent - users see exactly what they're paying

### Target Users
- Developers who already pay for AI coding tools
- BYOK makes it very cheap (just realtime API costs)
- Can self-host or use managed option

## Existing Assets to Leverage

1. **Existing LiveKit integration** - build on current voice infrastructure
2. **Existing Android voice app** - extend for this use case
3. **Planned iOS VoIP app** - can share architecture

## Module Structure (Proposed)

```
voicecodemanager/
├── hub/
│   ├── __init__.py
│   ├── main.py              # FastAPI app entry
│   ├── session.py           # Session management
│   └── state.py             # State handling
├── agents/
│   ├── __init__.py
│   ├── base.py              # Base agent adapter interface
│   └── claude_code.py       # Claude Code hook integration
├── channels/
│   ├── __init__.py
│   ├── base.py              # Base channel interface
│   ├── livekit.py           # LiveKit voice channel
│   └── telegram.py          # Telegram text channel
├── llm/
│   ├── __init__.py
│   └── voice_bridge.py      # LiveKit AI pipeline integration
├── security/
│   ├── __init__.py
│   └── redaction.py         # Sensitive data redaction
└── config/
    ├── __init__.py
    └── settings.py          # Configuration management
```

## MVP Milestones

### Phase 1: Core Loop
- [ ] Basic hub with FastAPI
- [ ] Claude Code hook that sends approval requests to hub
- [ ] LiveKit voice channel (console mode)
- [ ] Simple approve/deny flow working

### Phase 2: Natural Language
- [ ] Voice LLM integration via LiveKit Agents
- [ ] Natural language understanding for commands
- [ ] Context forwarding (what Claude Code shows user)
- [ ] Summarization for long outputs

### Phase 3: Text Fallback
- [ ] Telegram bot integration
- [ ] Fallback when voice not answered
- [ ] Rich chat support in Telegram

### Phase 4: Polish
- [ ] AFK toggle mechanism
- [ ] Multi-project session switching
- [ ] Sensitive data redaction
- [ ] Basic configuration/settings

## Open Questions

1. ~~Exact Claude Code hook API surface - need to review docs~~ ✅ Documented below
2. LiveKit Agents console mode specifics
3. Best approach for realtime LLM key configuration (env vars vs config file)
4. How to handle rapid successive approvals without being annoying

## Claude Code Hooks Reference

### All 8 Hook Events

| Event | Trigger | Can Block? | Use for VoiceCodeManager |
|-------|---------|------------|--------------------------|
| **PreToolUse** | Before tool execution | ✅ Yes | **Primary hook** - intercept permission requests |
| **PostToolUse** | After tool completes | ✅ Yes | Notify completion, log results |
| **PermissionRequest** | When user sees permission dialog | ✅ Yes | Auto-approve/deny from voice response |
| **UserPromptSubmit** | When user submits a prompt | ✅ Yes | Could intercept prompts |
| **Stop** | When agent finishes responding | ✅ Yes | Notify session end |
| **SubagentStop** | When subagents finish | ✅ Yes | Track subagent completion |
| **SessionStart** | Session begins/resumes | ❌ No | Load context, initialize connection to hub |
| **Notification** | Claude sends alerts | ❌ No | Forward notifications to voice |

### Key Hooks for Permission Interception

For the MVP, **PreToolUse** and **PermissionRequest** are the critical hooks.

#### Configuration Example

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/voicecodemanager/hook_handler.py",
            "timeout": 300
          }
        ]
      }
    ]
  }
}
```

### Hook Input (stdin JSON)

The hook script receives JSON on stdin with the following structure:

```json
{
  "session_id": "abc123",
  "cwd": "/home/user/project",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm install lodash",
    "description": "Install lodash package"
  },
  "tool_use_id": "toolu_01ABC..."
}
```

### Control Responses

**Allow (approved via voice):**
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "Approved by developer via voice"
  }
}
```

**Deny (rejected via voice):**
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Denied by developer: wait until I review"
  }
}
```

**Ask (show permission dialog - default):**
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "ask"
  }
}
```

### Matchers

- Exact: `"Bash"`, `"Write"`, `"Edit"`
- OR pattern: `"Edit|Write|Bash"`
- Wildcard: `"mcp__*"`, `"Notebook.*"`
- All tools: `"*"` or `""`

### Configuration Locations

1. **User-level**: `~/.claude/settings.json`
2. **Project-level**: `.claude/settings.json`
3. **Local (not committed)**: `.claude/settings.local.json`

### Environment Variables

- `CLAUDE_PROJECT_DIR` - Project root directory
- `CLAUDE_ENV_FILE` - For persisting env vars (SessionStart only)

### Exit Code Behavior

| Code | Effect |
|------|--------|
| **0** | Success, JSON output parsed |
| **2** | **Blocks tool execution**, stderr shown as error |
| Other | Non-blocking error, continues |

### References

- [Claude Code Hooks Official Docs](https://code.claude.com/docs/en/hooks)
- [claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery)
- [Claude Agent SDK Hooks](https://platform.claude.com/docs/en/agent-sdk/hooks)

## Future Roadmap (Post-MVP)

- Visual companion app for code/diffs
- Phone/PSTN via Twilio
- WhatsApp Business API
- Slack integration
- Cursor and Codex agent support
- Auto-approve policies/rules ("approve all file reads")
- Voice biometrics authentication
- Team/multi-user support
