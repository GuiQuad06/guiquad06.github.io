---
layout: default
title: Doom Emacs Cheatsheet
---

# DOOM Cheatsheet

- [General](#general)
- [SPC p (project)](#spc-p-project)
- [SPC (general commands)](#spc-general-commands)
- [SPC f](#spc-f)
- [SPC b](#spc-b)
- [SPC o (open a component)](#spc-o-open-a-component)
- [CTRL-w](#ctrl-w)
- [M-x : org-mode (toto.org)](#m-x--org-mode-totoorg)
- [Tags](#tags)
- [Checkboxes](#checkboxes)
- [EDIFF](#ediff)

## General

- VIM bindings ok ! (hjkl - `:q` `:w` - o, dd, 2w, etc...)
- `ALT-x` pour les commandes (packages installed such as tldr...), projectile indexer...

## SPC p (project)

- `D` (iscover project in folder)
- `p` (switch to indexed project)
- `g` (configure)
- `c` (ompile)
- `t` (est)

## SPC (general commands)

- `SPC` (find file in project)
- `.` (find file)
- `*` (search for symbol in code)

## SPC f

- `f` (ind file)
- `F` (ind file from here)
- `D` (elete file)
- `p` (config files)

## SPC b

- `B` (switch buffer)
- `N` (new empty buffer)

## SPC o (open a component)

- `p` (treemacs)
- `e` (Shell)
- `a a` (genda)
- `a t` (odo list)

## CTRL-w

- `v` : vertical split editor
- `s` : horiz split editor

## M-x : org-mode (toto.org)

- `*` / `**` / `***` for headlines
- `tab` to expand/hide
- `M-j` / `M-k` to reorder
- `M-Enter` to add a headline
- `C-Enter` to add a headline with the TODO mark
- highlight, `SPC m l`, paste the link
- `SPC h v` : change variable
- TODO lists (`SPC m t` to change status)
- `SPC m d t` to add a deadline and make it visible on Agenda
- `Shift-arrows` to change priority of a task

## Tags

- `SPC m q`
- `SPC o a m` (to search by Tag)

## Got to definitions

- `C-]` for going to definition
- `C-t` for going back

## Checkboxes

- `[ ]` Press enter to change the state
- On headline add `[/]` plus `C-c C-c` to have a status bar

## EDIFF

- `SPC e d` to open the diff view between two existing buffers

## ORG Mode strategy / workflow (without capture mode - personal preferences)

### 1. File Architecture (`~/org/`)
No dedicated `projects.org` file (high-level tracking and dashboards stay in Excel to avoid redundancy).

* **`inbox.org`**: Quick-capture staging area (ideas, tasks, questions during meetings) to be sorted at the end/start of the day.
* **`agenda.org`**: Active dated todo list (`SCHEDULED` for planning, `DEADLINE` for actual due dates) combining technical tasks and project actions.
* **`meetings.org`**: Meeting minutes, logged decisions, and associated action items.
* **`notes.org`**: Technical and methodological knowledge base (procedures, architecture, commands, lessons learned).
* **`archive.org`**: Completed tasks and old items moved out of the active agenda.

---

### 2. Location & Performance (Linux / WSL2 vs. Windows)
* **Source of truth on native `ext4` partition**: Keep `~/org` on the native Linux filesystem (WSL2 or Debian/Ubuntu machine) to avoid `/mnt/c` (9P) I/O slowdowns with Emacs, Git, `ripgrep`, and the shell prompt.
* **Occasional access from Windows**: Open via `\\wsl.localhost\<distro>\home\<user>\org` or export only generated files to a dedicated Windows folder.

---

### 3. Exports & Windows Communication
* **Target formats (`ox-md` / `ox-html`)**: Limit export to the current *subtree* (`C-s` in `org-export-dispatch`) to share only the relevant section:
  * **Markdown (`.md`)**: For Git repositories, technical wikis, tickets, or viewing in VS Code.
  * **HTML (`.html`)**: For quick viewing in a Windows browser or formatted copy-pasting.
  * *Final format choice (MD vs. HTML) to be confirmed based on the tools in place once on the job.*
* **No direct email sync**: No complex SMTP setup inside Emacs (due to corporate MFA/security constraints). Rely on file exports or copy-pasting into the Windows email client.

---

### 4. Sync & Backup (Git)
* **Private Git repository**: Version-control `~/org` on an internal/authorized private repo to sync easily between the Windows laptop (WSL2) and the Linux machine while keeping a full history.
* **Minimal `.gitignore`**: Exclude Emacs temporary and lock files (`.#*`, `#*#`, `*~`, `*.org_archive~`).
* **Workflow**: `git pull` on startup, `git commit` / `git push` via Magit (`SPC g g`) at the end of a session.

---

### 5. Editing & Viewing on Windows (VS Code)
* **Doom Emacs** remains the primary engine (agenda, refiles, clean exports).
* **VS Code extensions** as a fallback for quick viewing or minor edits on Windows:
  * **`org-vscode`** (`realDestroyer.org-vscode`): The most feature-complete option (TODOs, dates, folding, preview).
  * **`OrgDown`** (`idears-org.orgdown-vscode`): Lightweight alternative focused on readability and folding.

[Back to Tools](./)
