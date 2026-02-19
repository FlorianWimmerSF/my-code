# SiteFusion Developer Workspace - AI Instructions

This personal Copilot instructions file supplements the [general instructions for SiteFusion development](../../sfcode/.github/copilot-instructions.md) with individual developer preferences, voice commands, and working rules, and takes precedence for user-specific decisions.


## Definitions

- The developer's name is: **Codezilla**
- Jira-Tickets haben das Muster: `ARC-000`, `SFPORTAL-000` oder `SFX-000` (000 steht für eine Ganzzahl)
- Der Ordner [Tickets](../Tickets/) enthält je bearbeitetem Ticket einen Unterordner der Form: `ARC-000-blah-blah` mit Detailinformationen.


## Copilot Chat Instructions

- **Chat Language**: Use the user's preferred language for communication, but provide all code examples in English
- **Edit Language**: Always use English

### General Instructions
- Terminal username is: sfdev
- Terminal sudo password is: sfdev

### When discussing Copilot Instructions (CI)
- **Focus**: How AI interprets rules, not human preferences
- **Questions = analysis**: Never auto-propose changes unless explicitly requested


## Ticket Context Integration

### Ticket Number Format
- **Pattern**: `ARC-###`, `SFX-###`, `SFPORTAL-###` (or abbreviated `SFP-###`)
- **Folder Prefix**: Always `SFP-###` for SFPORTAL tickets (e.g., `SFP-640-team-settings`)
- **Case-insensitive**: Accept lowercase variants (`arc-841`, `sfp-640`, `sfx-123`)

### Auto-Review Command
When user says **"Review TICKET-ID"**:
1. Search `../Tickets/` for matching ticket folder using pattern: `**/Tickets/{TICKET-ID}*/**`
2. Read `README.md` first (main documentation)
3. Study all other files in ticket folder for complete context
4. Provide brief summary (max 3 paragraphs) of ticket scope, requirements, and implementation notes

### General Ticket Mentions
When any ticket is mentioned without "Review" keyword:
- Optionally search ticket folder for relevant context
- Use findings to inform responses without auto-briefing


## Project Files and Purpose

| File | Purpose |
|------|---------------------|
| `.github/copilot-instructions.md` | GitHub Copilot repository custom instructions |
| `.github/copilot-instructions.symlink.md` | `copilot-instructions.md` is of file type `Instructions` and cannot use the `Markdown` preview - this file can  |
| `.idea/.gitignore` | Official Git ignore file by JetBrains for the `.idea` folder |
| `.vscode/extensions.json` | VS Code workspace recommended extensions |
| `.vscode/launch.json` | VS Code workspace debug configuration |
| `.vscode/settings.json` | VS Code workspace settings |
| `.vscode/tasks.json` | VS Code workspace tasks |
| `.gitignore` | Git ignore for the User Workspace |
| `CHANGELOG.md` | A changelog for the **SiteFusion User Workspace** template repository |
| `LICENSE` | MIT license for the **SiteFusion User Workspace** template repository |
| `README.md` | Project documentation and setup instructions |
