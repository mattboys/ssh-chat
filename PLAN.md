# Plan: SSH Terminal as a Modern Chat App (Android)

## Product shape

- **One chat thread = one live SSH session** (or one saved “conversation” that reconnects with the same profile).
- **Thread list** shows hosts, nicknames, connection state, and last activity—like a messaging app’s inbox.
- **Inside a thread**, the UI feels like a secure messenger: scrollable transcript, composer at the bottom, rich affordances on long-press, and optional metadata (latency, cipher, jump host).

This document locks **v1 building blocks** (SSHJ + Jetpack Compose + Room), explains how terminal semantics map to messages, and adds a **GitHub Actions** CI shape that stays free and fast on hosted runners. Heavier options (native SSH, full chat SDK backends, emulator gates) are explicitly **out of v1** unless requirements change.

---

## Recommended stacks (v1 — locked)

v1 optimizes for **velocity**, **Play-friendly review surface**, and **CI that needs only JDK + Android SDK + Gradle** (no NDK for SSH, no chat-backend secrets in pipelines).

### 1) SSH & terminal I/O — **SSHJ** (`hierynomus/sshj`) — v1 default

- **Why**: Mature Apache-2.0 Java/Kotlin-friendly library with shell channels, PTY-style sessions, SCP/SFTP, port forwarding, and **Android-oriented configuration** (`AndroidConfig` in upstream docs). Ships on Maven Central; integrates cleanly with **Kotlin coroutines** via `Dispatchers.IO` and streaming readers.
- **How you use it**: Open a session per thread; attach stdin/stdout/stderr (and merge stderr into transcript or style it differently). Run reader loops on a background dispatcher; expose chunks to the UI as a cold/hot **Flow** or channel.
- **Operational note**: Stay on a **current release** and track security advisories (e.g. protocol-level fixes like Terrapin-class issues are handled in maintained SSH stacks—pin versions deliberately).
- **CI note**: Pure JVM/Kotlin dependency—no JNI/NDK toolchain required for the transport layer.

**Deferred alternatives** (revisit only if SSHJ constraints bite; each increases build and release complexity):

| Alternative | Tradeoff |
|-------------|----------|
| **Apache MINA SSHD** (as client) | Very capable; heavier API surface; strong for advanced SSH features and testing doubles. |
| **libssh2 / OpenSSH via JNI** (Termux / ConnectBot-style) | Strong algorithm parity; **NDK**, ABI splits, and longer CI—**not v1**. |
| **Process + local binary** (static OpenSSH) | Powerful; packaging, updates, and Play policy review are harder than a library dependency. |

**v1 stance**: SSHJ + strict host-key policy + encrypted credential storage (Keystore / encrypted storage).

### 2) Chat-style UI — **Jetpack Compose + Material 3 + Room** — v1 default

- **What you build**: **Material 3** transcript and thread list; a small in-house **transcript model** (`LazyColumn` + `stickyHeaders` for system events, swipe actions, haptics). **Room** is the single source of truth for lines and thread metadata; UI observes via **Flow**.
- **Why v1**: SSH transcripts are **append-heavy**, not arbitrary CRUD chat—local persistence and Compose cover the product without a messaging backend. Builds stay **offline-reproducible** in CI.
- **Accompanist** (permissions, system UI) only where needed.

**Stream Chat SDK for Android** (`GetStream/stream-chat-android`): treat as **optional design reference** (lists, composer chrome, accessibility patterns)—**not a v1 Gradle dependency**. If you later add collaboration, multi-device sync, or shared snippets, you can evaluate **Stream self-hosted/cloud** or another backend; that path introduces **API keys, network-dependent tests, and heavier CI**—defer until there is a concrete feature need.

---

## Mapping terminal semantics to the messaging paradigm

Treat each logical unit in the UI as a **message** with a **role** and **rendering hints** (not as raw escape sequences dumped into one bubble).

| Concept | Chat analogue | Implementation notes |
|---------|---------------|------------------------|
| User command line | **Outbound message** | One bubble per submitted line (or per “send” action); optional “draft” state in composer before send. |
| Remote stdout | **Inbound message stream** | Batch output into bubbles by **idle timeout** (e.g. 50–120 ms), **newline boundaries**, or **prompt heuristics** (shell-specific, best-effort). |
| Remote stderr | **Inbound “system” or tinted inbound** | Same model as stdout but different bubble color/icon; or merge with stderr tag inside one bubble. |
| Escape sequences / cursor moves | **Not chat bubbles** | Run a **terminal emulator core** (after chat-mode MVP; see **Phasing** below) off-screen or in a hidden surface; **snapshot to chat** when the visual line stabilizes, or offer a **“raw terminal” toggle** for full-screen ANSI fidelity. |
| Window title / OSC | **Thread subtitle updates** | e.g. show `user@host:path` in the top app bar. |
| Connection events | **System messages** | “Connected”, “Host key verified”, “Reconnecting…”, “Disconnected (reason)”. |
| SFTP / file pick | **Attachment flow** | Map to “attachment” UX: queued transfer messages with progress—without pretending SSH is MMS. |

**Feature-rich angle**: Offer **two render modes** per thread:

1. **Chat mode** (default): semantic chunks, readable history, reactions map to **actions** (below).
2. **Terminal mode** (toggle): full **terminal emulator** view for `vim`, `htop`, TUIs—backed by the same session.

**Phasing (product + CI)**: Ship **chat mode and transcript persistence** in v1 first. **Terminal mode** lands **after** the transcript MVP so early CI stays **Gradle-only**; a maintained emulator core (e.g. Termux-style concepts, or another Apache/MIT core) may pull in **native code**—when that lands, add **NDK setup** and optional **split CI jobs** (see GitHub Actions below). Prefer a **maintained open-source core** rather than reinventing ANSI parsing.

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

Order aligns **user value** and **CI**: early phases run on **lint + unit tests + `assembleDebug`** only; **instrumentation / emulator** and **NDK-heavy** checks attach when the corresponding code exists.

1. **SSH shell proof-of-concept**: connect, PTY, echo, resize, host key pinning, disconnect/reconnect (SSHJ).  
2. **Transcript MVP**: outbound line bubbles + inbound coalesced bubbles + system messages (Compose + Room).  
3. **Thread list + persistence**: hosts, identities, last used; threads map 1:1 to sessions.  
4. **Terminal mode toggle** (TUI fidelity; emulator core—expect **NDK** and optional **emulator CI job**).  
5. **Suggestions strip + history**.  
6. **Macros / reactions-as-metadata**.  
7. **Hardening**: certificate rotation, audit logging option, fuzzed ANSI parser upgrades; add **static analysis jobs** (e.g. Detekt) when adopted.

---

## GitHub Actions CI (free hosted pipeline)

Use **GitHub-hosted `ubuntu-latest`** runners. For **public** repositories, standard Linux minutes are effectively unlimited for typical Gradle jobs. For **private** repositories, free tier minutes are limited—keep the **default PR pipeline lean** and run **Android Emulator** or **multi-ABI NDK** jobs **sparingly** (e.g. nightly or pre-merge label), not on every push.

### Default workflow (v1 — always on PR / main)

Add something like `.github/workflows/android-ci.yml` that:

1. **Checkout** — `actions/checkout@v4`.
2. **JDK** — `actions/setup-java@v4` with **Temurin 17** (or the project’s chosen LTS), `cache: gradle` where applicable.
3. **Android SDK** — use a maintained action (e.g. `android-actions/setup-android@v3`) or install command-line tools and accept licenses via `sdkmanager` so **`compileSdk` / build-tools** match the repo.
4. **Gradle** — `gradle/actions/setup-gradle@v4` (or current equivalent) for **dependency and wrapper caching**.
5. **Verify** — run `./gradlew lint test assembleDebug` (adjust modules/flavors if the project splits them).

No **Stream API keys** or chat backend are required for this pipeline under the v1 stack above.

### When to add jobs (later)

| Trigger | Job idea |
|---------|----------|
| After **terminal mode / native emulator** | **NDK** + possibly **ABI-specific** `assemble` matrix; cache NDK and `.cxx`. |
| **UI / instrumentation** tests | **Emulator** job (e.g. `reactivecircus/android-emulator-runner` or Google’s emulator action)—**optional** or **scheduled** on private repos to save minutes. |
| **Hardening phase** | Separate workflow or job for **Detekt**, **dependency submission** / supply chain, or **lint variants** without blocking the fast path. |

### Secrets

Store **signing keys** and **Play upload** credentials outside the default PR workflow; use **GitHub Environments** with protection rules and **encrypted secrets** only on **release** or **manual** workflows—not on every fork PR unless you accept the risk model.

---

## What “done” looks like

- Threads map 1:1 to sessions; reconnect restores **credentials and transcript** (optional).  
- Chat mode is readable; terminal mode handles **interactive TUIs**.  
- Completion and macros measurably reduce typing on mobile.  
- Reactions and emoji either **do nothing to the wire** or map to **explicit, user-defined macros**—never surprise executes.

**v1** locks **SSHJ** for transport and **Compose + Room** for presentation so the app and **default GitHub Actions pipeline** stay simple; **native SSH**, **Stream-backed sync**, and **terminal-native** layers remain **swap-in decisions** after v1 ships, without blocking initial CI or product scope.
