<p align="center">
  <img src="docs/images/wordmark.png" alt="Loop Studio" width="420">
</p>

<p align="center"><b>Plan, build and ship your game projects in one desktop app.</b><br>
Made for UEFN creators, and just as useful for Unreal, Unity and Roblox projects.</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version for Windows</b></a>
  &nbsp;·&nbsp; <a href="CHANGELOG.md">What's new</a>
  &nbsp;·&nbsp; <a href="SECURITY.md">Security</a>
</p>

---

![Today: your tasks, calendar and projects at a glance](docs/images/today.png)

## What you can do

| | |
| --- | --- |
| **Today** | A dashboard you arrange: open tasks, calendar, projects, notes and shortcuts. |
| **My Tasks** | Every task and Development item across your workspaces, with filters, search, sorting and a Timeline. Tasks can repeat and can live without a project. |
| **Projects** | Pages, boards, tables and a Development workflow per project: Game design, mechanics, UI, audio, Marketing and more, with flowcharts and a timeline. |
| **Calendar** | Calendar and Timeline views of the same events, deadlines and releases. |
| **Library** | Packages, blueprints and UEFN asset collections, optionally kept in a Google Drive folder per workspace. |
| **Skills** | One list of AI skills for Claude Code, Codex and Antigravity, with import and export through your own GitHub repository. |
| **Editing tools** | Converter, VAT Studio, Item FX, Sprite Sheet Studio and Loop UI Studio. |
| **Explorer** | A fast file manager with previews. It can also open on its own. |

Loop NEXUS (AI agents) is in **beta** and not available yet.

<p align="center">
  <img src="docs/images/my-tasks.png" alt="My Tasks with filters" width="49%">
  <img src="docs/images/projects.png" alt="Projects" width="49%">
</p>

## Requirements

- Windows 10 or 11, 64-bit
- About 1.2 GB of free disk space
- Optional: a Google account to sync and share workspaces. Loop Studio also works on one PC without an account.
- Optional: your own Claude, Codex or Antigravity account for AI features.

## Install

1. Open the [latest release](../../releases/latest).
2. Under **Assets**, download `Loop-Studio-Setup-<version>.exe`.
3. Run it. Loop Studio installs for your Windows account and opens by itself.

**"Windows protected your PC"**: the installer is not code-signed with a paid certificate yet, so SmartScreen may warn you. If you downloaded it from this page, choose **More info › Run anyway**.

**Check the file (optional)**: in PowerShell, run `Get-FileHash .\Loop-Studio-Setup-<version>.exe -Algorithm SHA256` and compare it with the SHA-256 in the release notes.

## Updates

From version 1.8.1, Loop Studio updates itself:

- It checks this page when it starts and about every 30 minutes, without any account.
- New versions download in the background. Each one is verified against a signature built into the app before it can install.
- When it's ready, choose **Restart & Update**, or keep working: it installs the next time you close Loop Studio.
- Your workspaces, projects, tasks, settings and sign-ins stay as they are.

**Coming from an older version?** Versions before 1.8.1 can't find updates here. Install the latest version once by hand; your data is kept. After that, updates arrive by themselves.

## Your data

- Device-only workspaces stay on your PC.
- Signed-in workspaces sync through Google Firebase and are shared only with their members.
- Google Drive and GitHub are optional. Loop Studio uses your own accounts, and you can disconnect them at any time.
- Your AI provider receives only what you send to it.

## Help and feedback

- Found a bug? [Open an issue](../../issues/new/choose).
- Security problem? Please follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

---

Loop Studio is proprietary software. See [LICENSE.md](LICENSE.md). It is an independent product and isn't affiliated with or endorsed by Epic Games, Unity, Roblox, Anthropic, OpenAI or Google.
