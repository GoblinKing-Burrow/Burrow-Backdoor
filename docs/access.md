# Agent access

## Diagnostic scope and two administrative grants

| Access | Who has it | What it allows |
| --- | --- | --- |
| Own diagnostics | Agents using enabled Backdoor | Caller-authorized agent/session records, shared health/inventory summaries, and the agent identity/execution-assignment directory |
| Global diagnostics | Agents selected in **Global Access** | Cross-agent diagnostics plus installation-wide Forge/mod job and pending-operation diagnostics |
| Mod administration | Agents selected under **Admin Access → Mod management**, with `mod-management-v1` approved | The eight sanitized inventory, refresh, lifecycle and durable operation tools |
| Full Core API | Agents independently selected under **Core API Access**, with `core-api-v1` separately approved | `burrow_api_request`: all home-Core API routes and methods, including private data, writes and newly added endpoints |

Global diagnostics do not grant administration. Neither administrative grant adds global scope to the diagnostic tools, and mod-management approval does **not** implicitly approve full API access. Selecting an `agentId` in tool arguments never establishes caller identity. However, an agent granted full API access can read private cross-agent data through the API; diagnostic scoping is not a restriction on this broader capability.

!!! danger "Full API is not another diagnostic permission"
    `core-api-v1` allows powerful writes, settings changes, data deletion and unsanitized private API reads. Each administrative capability has its own agent list; approval alone does not assign an agent. There is no separate per-tool or per-endpoint grant. Grant full API only to agents selected for that responsibility.


## Set access

Open **Settings → Backdoor → Global Access**. Check the agents that should see cross-agent diagnostics, then choose **Save changes**.

Open **Admin Access**. Under **Mod management**, approve the capability and select trusted agents for the durable lifecycle tools. Choose **Save changes**. Open **Core API Access**, separately approve the capability and select agents for the unrestricted API tool, then choose **Save changes**. The lists are independent: an agent can have management access, API access, both, or neither. Newly granted host capabilities require a Core restart; follow the panel's restart notice. Agent assignments and capability grants are separate parts of the authority record. The restart flag is a save-time signal, not persistent restart tracking; see the [operator API](operator-api.md).

To revoke access, uncheck the relevant assignment or capability and save. Core checks authority on each API admission and again before starting queued management mutations. Revoking access does not undo a completed change; a request or operation already in progress may have committed. A saved new grant does not retroactively create `context.coreApi` in an existing host.

Unavailable agent assignments remain visible so operators can deliberately retain or remove them. Each panel refreshes before saving and preserves the other panels’ fields and unrelated grants. Updates are complete replacements and last-writer-wins; coordinate simultaneous operator edits.

Public Backdoor 2026.12.16 and later check the full replacement before sending it and again after refreshing current settings. Each assignment or grant list allows up to 256 unique IDs, including unavailable entries. IDs must be nonempty, contain no ASCII control characters, and fit both 128 UTF-16 code units and 256 UTF-8 bytes. If validation fails, the UI identifies the affected panel and retains the draft without submitting it. If unavailable assignments changed since the panel loaded, reload and review them before saving.

Backdoor loads on a compatible Core even without either administrative grant. If Core does not expose the effective API capability, `burrow_api_request` returns `{"ok":false,"error":"core_api_unavailable"}`. Ordinary diagnostics remain available. Tool discovery is not proof of authorization or of an effective host grant.

## Drafts and layout

Global Access, Admin Access and Core API Access use independent save scopes in the same single-form layout, with separate approvals and agent selection. Matching Public 2026.12.30 Core and Mod builds use the shared Settings category-bar **Save changes** and **Discard**. Dirty sections remain mounted across subsection/category navigation. Save attempts independent pending scopes serially, preserving confirmed writes and remaining failures. Destructive editor replacement and leaving Settings use Save/Discard/Stay. Older compatible hosts retain local controls.

Failed saves preserve the affected drafts. The host must provide `setDraft`, `navigate` and `confirm`; older incompatible hosts display an update message rather than unguarded controls.

## Trusted caller identity

Core supplies the active agent, session, conversation, and run identity. This identity determines authorization and is recorded on management operations. The agent cannot impersonate another caller through tool arguments, headers or request bodies. Browser cookies, operator login, bearer tokens, and Node Goblin target selection are not the authority source for internal agent tool calls.

The Settings page itself uses Core's operator access API and follows Core's configured external authentication mode. API tokens do not grant operator access. The internal API tool does not weaken those external authentication rules or give the settings UI an arbitrary API client. See the [operator API reference](operator-api.md).

## Shared agent directory

`burrow_list_agents` exposes agent identities and execution assignments without global diagnostic access. Disabled agents are included by default; set `includeDisabled: false` to filter them. This directory visibility does not grant access to other agents' sessions or records.
