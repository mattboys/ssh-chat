# Plan: SSH Terminal as a Modern Chat App (Android)

## Product shape

- **One chat thread = one live SSH session** (or one saved “conversation” that reconnects with the same profile).
- **Thread list** shows hosts, nicknames, connection state, and last activity—like a messaging app’s inbox.
- **Inside a thread**, the UI feels like a secure messenger: scrollable transcript, composer at the bottom, rich affordances on long-press, and optional metadata (latency, cipher, jump host).

This document picks **two primary open building blocks** (SSH + chat UI), explains how terminal semantics map to messages, and lists **simpler alternatives** where a full chat SDK or native SSH stack would be heavier than the product needs.

---

## Recommended stacks (primary choices)

### 1) SSH & terminal I/O — **SSHJ** (`hierynomus/sshj`)

- **Why**: Mature Apache-2.0 Java/Kotlin-friendly library with shell channels, PTY-style sessions, SCP/SFTP, port forwarding, and **Android-oriented configuration** (`AndroidConfig` in upstream docs). Ships on Maven Central; integrates cleanly with **Kotlin coroutines** via `Dispatchers.IO` and streaming readers.
- **How you use it**: Open a session per thread; attach stdin/stdout/stderr (and merge stderr into transcript or style it differently). Run reader loops on a background dispatcher; expose chunks to the UI as a cold/hot **Flow** or channel.
- **Operational note**: Stay on a **current release** and track security advisories (e.g. protocol-level fixes like Terrapin-class issues are handled in maintained SSH stacks—pin versions deliberately).

**Robust alternatives** (pick if SSHJ constraints bite):

| Alternative | Tradeoff |
|-------------|----------|
| **Apache MINA SSHD** (as client) | Very capable; heavier API surface; strong for advanced SSH features and testing doubles. |
| **libssh2 / OpenSSH via JNI** (Termux / ConnectBot-style) | Maximum parity with desktop OpenSSH behavior and algorithms; **more native build complexity** and NDK maintenance. |
| **Process + local binary** (only if you already ship a trusted static OpenSSH) | Powerful but packaging, updates, and policy review on Play are harder than a library dependency. |

For **most teams**, SSHJ + strict host-key policy + encrypted credential storage is the best balance of **security review surface** and **velocity**.

### 2) Chat interface — **Stream Chat SDK for Android (Jetpack Compose)** (`GetStream/stream-chat-android`)

- **Why**: Open-source (Apache-2.0) UI kit with **channels, threads, reactions, typing indicators, lists, and composer patterns** already designed for mobile. The **Compose** module matches a “modern chat” brief and reduces time spent on scroll position, reordering, placeholders, and accessibility.
- **Caveat**: The SDK is built around Stream’s **client and channel model**. For a purely local SSH app you have two integration patterns:
  1. **Hybrid**: Use Stream’s **Compose components as patterns** (copy architectural ideas) but back your transcript with **local Room/SQLite + Compose**—lowest coupling, no chat backend.
  2. **Full SDK**: Connect to Stream (self-hosted or cloud) only for **UI/state sync** if you later add collaboration, shared snippets, or multi-device history—**not required** for v1.

**Simpler alternative (often better for v1)**:

- **Jetpack Compose + Material 3** + a small in-house **transcript model** (`LazyColumn` + `stickyHeaders` for “system events”, swipe actions, haptics). Add **Accompanist** (permissions, system UI) only where needed.
- **Why**: SSH transcripts are **append-heavy**, **not** typical CRUD chat with arbitrary edits—many chat SDK features are unused unless you lean into reactions, pins, and search metadata.

**Summary**: **Stream Compose = fastest path to a polished chat chrome**; **plain Compose + Room = leanest long-term ownership** if you never need a real-time messaging backend.

---

## Mapping terminal semantics to the messaging paradigm

Treat each logical unit in the UI as a **message** with a **role** and **rendering hints** (not as raw escape sequences dumped into one bubble).

| Concept | Chat analogue | Implementation notes |
|---------|---------------|------------------------|
| User command line | **Outbound message** | One bubble per submitted line (or per “send” action); optional “draft” state in composer before send. |
| Remote stdout | **Inbound message stream** | Batch output into bubbles by **idle timeout** (e.g. 50–120 ms), **newline boundaries**, or **prompt heuristics** (shell-specific, best-effort). |
| Remote stderr | **Inbound “system” or tinted inbound** | Same model as stdout but different bubble color/icon; or merge with stderr tag inside one bubble. |
| Escape sequences / cursor moves | **Not chat bubbles** | Run a **terminal emulator core** (see below) off-screen or in a hidden surface; **snapshot to chat** when the visual line stabilizes, or offer a **“raw terminal” toggle** for full-screen ANSI fidelity. |
| Window title / OSC | **Thread subtitle updates** | e.g. show `user@host:path` in the top app bar. |
| Connection events | **System messages** | “Connected”, “Host key verified”, “Reconnecting…”, “Disconnected (reason)”. |
| SFTP / file pick | **Attachment flow** | Map to “attachment” UX: queued transfer messages with progress—without pretending SSH is MMS. |

**Feature-rich angle**: Offer **two render modes** per thread:

1. **Chat mode** (default): semantic chunks, readable history, reactions map to **actions** (below).
2. **Terminal mode** (toggle): full **terminal emulator** view for `vim`, `htop`, TUIs—backed by the same session.

For the emulator layer, prefer a **maintained open-source core** (e.g. **Termux’s terminal emulator** concepts, or another Apache/MIT emulator) rather than reinventing ANSI parsing.

---

## Auto-completion and faster typing

Mobile keyboards are the bottleneck; completion should be **local-first** and **session-aware** where possible.

1. **Suggestion strip (chips) above the composer**  
   - Sources: **shell history** (per thread), **static snippet library** (`git`, `kubectl`, `ssh` templates), **recent commands across threads** (optional, privacy-gated).  
   - For remote-aware completion without a full shell integration: optional **lightweight “completion probe”** (e.g. run `compgen`-style helpers only when user opts in) — many servers won’t expose bash completion cheaply; **don’t block v1** on perfect remote tab completion.

2. **Trigger characters**  
   - On typing `/`, `$`, `@`, show **slash-commands** or **macro** picker (see emoji section).

3. **Hardware keyboard / large screens**  
   - Support **keyboard shortcuts** (Ctrl/Cmd idioms where Android reports them) on tablets and foldables.

4. **Platform leverage**  
   - **Inline autofill** is for credentials, not shell words—keep **credentials in Autofill/Passkeys** and **commands in your completion engine**.

---

## Emoji reactions → terminal commands (and safer variants)

Literal “emoji sends bytes to SSH” is surprising and unsafe. Prefer **explicit, user-visible mappings**:

| Pattern | Behavior | UX |
|---------|----------|-----|
| **Macro reaction** | Long-press emoji in picker → binds to a **saved command or snippet** | Clear label: “😀 runs: `git status`” |
| **Reaction on a message** | Adds **metadata only** (bookmark, “important”, “error”) | Does not transmit to shell; exports with logs |
| **Quick actions** (better discoverability) | Swipe message → **Re-run**, **Copy**, **Explain** (local only) | More intuitive than emoji for shell ops |
| **Slash commands** | `/up` → last command, `/clear` → local transcript clear | Familiar to power users |

**Defaults**: Ship **no hidden server-side emoji→command** mapping; require confirmation for anything destructive (`rm`, `dd`, `mkfs`, etc.).

---

## Android platform targeting (newer devices)

- **minSdk**: **26+** (baseline modern APIs); consider **28+** if you want to drop older SSL/TLS edge cases.
- **targetSdk / compileSdk**: **Latest stable** (e.g. 35+) for Play compliance and edge-to-edge defaults.
- **UI**: **Jetpack Compose**, **Material 3**, **edge-to-edge**, **predictive back** (Gesture Nav), dynamic color.
- **Background work**: Long sessions via **foreground service** + **user-visible notification** (Android 14+ restrictions); clear policy for **run in background** vs **disconnect on background** (user setting).
- **Security**: **Android Keystore** + **EncryptedFile** / **SQLCipher** (if needed) for keys; **BiometricPrompt** to unlock private keys; **per-app data isolation**; never log secrets.
- **Large screens**: **Window size classes**, split view on tablets/foldables (thread list + transcript).
- **Accessibility**: TalkBack labels for connection state, semantic headings for system messages.

---

## Architecture sketch

```mermaid
flowchart TB
  subgraph ui [Compose UI]
    ThreadList[Thread list]
    Transcript[Transcript / Terminal toggle]
    Composer[Composer + suggestions]
  end
  subgraph domain [Domain layer]
    SessionMgr[Session manager]
    TranscriptModel[Transcript chunker]
    MacroEngine[Macros and reactions map]
  end
  subgraph data [Data]
    Room[(Room / SQLite)]
    Secrets[Keystore / DataStore]
  end
  subgraph net [Network]
    SSHJ[SSHJ session]
  end
  ThreadList --> SessionMgr
  Transcript --> TranscriptModel
  Composer --> MacroEngine
  SessionMgr --> SSHJ
  SSHJ --> TranscriptModel
  TranscriptModel --> Room
  SessionMgr --> Secrets
```

- **One coroutine scope per session**; structured concurrency for connect/read/write/cancel.
- **Single source of truth** for transcript lines in Room; UI observes via Flow.
- **Backpressure**: coalesce stdout chunks before DB writes to avoid UI jank.

---

## Implementation phases (technical, not calendar)

1. **SSH shell proof-of-concept**: connect, PTY, echo, resize, host key pinning, disconnect/reconnect.  
2. **Transcript MVP**: outbound line bubbles + inbound coalesced bubbles + system messages.  
3. **Terminal mode toggle** (TUI fidelity).  
4. **Thread list + persistence** (hosts, identities, last used).  
5. **Suggestions strip + history**.  
6. **Macros / reactions-as-metadata**.  
7. **Hardening**: certificate rotation, audit logging option, fuzzed ANSI parser upgrades.

---

## What “done” looks like

- Threads map 1:1 to sessions; reconnect restores **credentials and transcript** (optional).  
- Chat mode is readable; terminal mode handles **interactive TUIs**.  
- Completion and macros measurably reduce typing on mobile.  
- Reactions and emoji either **do nothing to the wire** or map to **explicit, user-defined macros**—never surprise executes.

This plan intentionally separates **transport** (SSHJ or native alternative) from **presentation** (Stream Compose or plain Compose) so either side can be swapped without rewriting the other.
