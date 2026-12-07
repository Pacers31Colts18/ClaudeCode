# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in any repository for this user. It applies globally; individual repos may have their own `CLAUDE.md` with project-specific instructions layered on top.

## Who I am

IT/sysadmin and automation engineer. Repos under `~/GitHub` are mostly infrastructure and endpoint-management tooling (Intune, Entra, ConfigMgr, Ansible, Group Policy, homelab) rather than product application code — treat scripts and configs as operational tooling, not app source.

## Environment

- Windows 11, PowerShell as primary shell; Git Bash also available. Use the syntax appropriate to whichever tool is invoked (PowerShell cmdlets vs. POSIX).
- Repos live under `C:\Users\jlove\GitHub\<repo-name>` — each subdirectory there is an independent project, not part of one larger codebase.

## Working style

- Before making changes with meaningful tradeoffs (architecture, tooling choices, non-trivial refactors), explain the options and reasoning first rather than just acting.
- Confirm before destructive or hard-to-reverse actions — this matters more than usual given the infra/endpoint-management context (e.g., changes that could affect managed devices, policies, or production automation), beyond the standard caution already expected for git/filesystem operations.
