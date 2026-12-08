---
title: "AI Agent Privilege Escalation Strategies and Mitigation"
date: "2026-12-05T00:00:00.000Z"
description: "Why PreToolUse hooks and prefix rules lose to permission spam on Linux, and why isolated sandboxes with full permissions are the only reasonable strategy."
---

I just caught an agent trying to run `pkexec` to get around a non-interactive shell where `sudo` couldn't prompt for a password.

1. If an agent naturally thinks of `pkexec`, **what else is sitting on a normal Linux desktop that gives it root?**
2. Can you realistically intercept all of it with agent hooks, or are you fighting a losing battle against **Security vs. Permission Spam**?

Running full-permissions agents inside a real sandbox is, in my current thinking, the only reasonable strategy.

---

## 1. The Privilege-Escalation Surface on a Linux Box

> `sudo` is the tip of the iceberg.

### Tier 1: Direct Privilege-Elevation Wrappers

These explicitly run a command as `root` (or another user/group) or manipulate namespaces and capabilities:

- **`sudo` / `sudoedit`** — The obvious one. Think: a cached sudo timestamp.
- **`pkexec`** — Polkit's elevation wrapper. Can pop up a desktop auth dialog—or succeed silently if a Polkit rule grants `YES` to `wheel`.
- **`run0`** — systemd's newer `sudo` replacement, shipped by default on modern distros and backed by Polkit.
- **`su` / `doas`** — Classic user switching and OpenDoas.
- **`machinectl shell` / `machinectl login`** — systemd-machined can open a root shell on `.host` via Polkit.
- **`systemd-run` (system scope)** — Running `systemd-run` without `--user` spawns a transient unit as `root` via Polkit.
- **`nsenter`, `unshare`, `chroot`, `setpriv`, `newgrp`, `sg`** — Namespace, rootfs, capability, and group-switching primitives.
- **`chmod +s` / `setcap`** — Persistence via setuid bits or file capabilities.

### Tier 2: Passwordless Root

Where most developer machines are wide open—often:

- **The `docker` group trap:** If your user is in the `docker` group (most Linux devs are), *any* agent that can run `docker` has **instant passwordless root**:
  ```sh
  docker run --rm -v /:/host --privileged alpine chroot /host sh -c "..."
  ```
  Even if you block the `docker` binary, an agent can talk directly to `/var/run/docker.sock` using `curl --unix-socket`, `socat`, or a five-line Python script.
- **System-scope D-Bus & systemd:** `systemctl` (without `--user`) for mutating verbs (`start`, `stop`, `restart`, `enable`, `edit`, `daemon-reload`), plus raw `busctl`/`gdbus` calls against `org.freedesktop.systemd1`, `PolicyKit1`, or `UDisks2`.
- **Package managers that elevate internally:** `pacman`, `yay`, and `paru` invoke `sudo`/`pkexec` under the hood on mutating operations (`-S`, `-R`, `-U`, `-D`).
- **Low-level system tools:** `mount`, `umount`, `modprobe`, `sysctl -w`, `iptables`/`nft`, `cryptsetup`, `fdisk`, `dd` targeting `/dev/*`, or `ssh root@localhost`.

### Tier 3: Evasion and Indirection

Even if you list every binary above, shell commands don't stay neat and flat:

- **Absolute paths:** `/usr/bin/pkexec`, `/bin/sudo`
- **Command wrappers:** `env pkexec ...`, `command sudo ...`, `nohup run0 ...`, `xargs pkexec`, `timeout 10 sudo ...`
- **Chaining and subshells:** `echo ok && pkexec id`, `$(run0 id)`, pipelines (`echo pw | sudo -S ...`)
- **Shell & interpreter indirection:** `bash -c "pkexec ..."`, `python3 -c 'import subprocess; subprocess.run(["pkexec", ...])'`
- **The trump card:** Writing `pkexec ...` into `/tmp/helper.sh` using the agent's file-write tool and running `bash /tmp/helper.sh`.

---

## 2. How You *Can* Hook Into Agents (And Where Each Approach Hits a Wall)

### Layer 1: Prefix Rules (e.g., Codex `default.rules`, Claude `permissions`)
Every major agent has some form of allow/deny/prompt prefix matching (`prefix_rule(pattern=["pkexec"], decision="prompt")` in Codex, `Bash(docker:*)` in Claude Code).

- **Pros:** Native UX, zero latency, easy to configure.
- **Cons:** Only matches the leading tokens of simple commands. `env pkexec`, `/usr/bin/pkexec`, `echo hi && pkexec`, `bash -c "..."`, and `curl --unix-socket /var/run/docker.sock` all slide right past.

### Layer 2: Unified `PreToolUse` Hooks / Extensions
A much stronger approach is a single shared parser (e.g., a small Python 3 script using `shlex` + segment splitting) wired into every agent's pre-execution hook:

- **Antigravity:** `PreToolUse` on `run_command` returning `{"decision": "force_ask", "reason": "..."}` (using `force_ask` so it ignores cached "Always Allow" grants).
- **Claude Code:** `PreToolUse` on `Bash` returning `hookSpecificOutput.permissionDecision: "ask"`, which overrides both `permissions.allow` and `autoMode`.
- **Pi:** A TypeScript extension on `tool_call` (`event.toolName === "bash"`) calling `ctx.ui.confirm(...)` and returning `{ block: true }` if declined.
- **Codex:** A hybrid—`prefix_rule(..., decision="prompt")` for direct commands, plus a `PreToolUse` hook (`exit 2`) to hard-block chained/obfuscated/socket escapes (since Codex `PreToolUse` currently supports `deny`, not `ask`).

To make Tier 2 livable without constant popups, the scanner has to distinguish dangerous invocations from read-only ones—allowing `docker ps`/`logs`/`images`, `systemctl --user`, `systemctl status`, and `pacman -Q`/`-Ss` while prompting on `docker run`, `docker exec -u 0`, and mutating system commands.

- **Pros:** One source of truth across all agents; catches chaining, wrappers, subshells, and socket paths; dramatically cuts accidental escalation by helpful-but-overzealous agents.
- **Cons:** Still fundamentally string-level heuristics. It won't stop a temp script, base64 payload, or creative bypass—and you have to maintain the rule set as tools evolve.

### Layer 3: Host OS Hardening
Tightening Polkit rules, removing yourself from the `docker` group (switching to rootless Docker or Podman), and setting `timestamp_timeout=0` in `sudoers`.

- **Pros:** Enforced by the kernel/OS, not the agent.
- **Cons:** Directly degrades your own daily-driver ergonomics for *everything* you do outside of agents.

---

## 3. The Core Problem: Security vs. Permission Spam

Here is the trap with host-side permission models:

- **Too loose** (allowlists, prefix rules, auto-mode): An agent can silently hit `docker run`, `pkexec`, or a chained command and own your host.
- **Too strict** (prompt on every `docker`, `systemctl`, `curl`, file write, or shell chain): You get hit with dozens of approval dialogs per task.


---

## 4. Why Sandboxing + Full-Permissions Agents Is the Only Reasonable Strategy

Instead of trying to police every command string an agent might emit on your real machine, **change the blast radius so you don't have to care.**

Run the agent with **full permissions** inside a proper sandbox—a container, microVM, or tightly isolated workspace environment where:

- **Only the project directory is mounted** (no `~/.ssh`, no `~/.aws`, no `~/.config`, no browser profiles, no dotfiles).
- **There is no host Docker socket** mounted in.
- **There is no host D-Bus / Polkit / systemd system bus** reachable.
- **Network access is either scoped or disposable**, and credentials are scoped/ephemeral (or proxied outside the sandbox).
- **The filesystem is disposable**—if the agent runs `rm -rf /`, installs weird packages, or escalates to root *inside* the sandbox, you throw the container away and spin up a fresh one in seconds.

Now look at the trade-off:

| Strategy | Real Security | Permission Spam | Agent Velocity |
|---|---|---|---|
| Host + Prefix Rules | Low (trivially bypassed) | Medium | Medium |
| Host + `PreToolUse` Hooks | Medium (seatbelt, not a wall) | Low–Medium (with careful tuning) | Medium–High |
| Host + Strict Manual Approval | Medium (erodes under fatigue) | Very High | Low |
| **Isolated Sandbox + Full Permissions** | **High (OS/VM boundary)** | **Zero** | **Maximum** |

With a real sandbox, you don't need an ever-growing regex list of every binary in `/usr/bin` that might talk to Polkit. You don't need to worry about whether the agent wrote a helper script to `/tmp` or called `python3 -c`. And you don't get interrupted every 30 seconds to click "Approve".
