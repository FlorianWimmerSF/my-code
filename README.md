# My personal SiteFusion Developer Workspace 

A **SiteFusion Developer Workspace** is a personal **VS Code workspace** for each SiteFusion Developer, containing their own settings, configurations, templates, and documentation. It is intended to be used together with the SiteFusion product repository workspaces within a **VS Code multi-root workspace**.

## Setup

- Setup the [copilot-instructions.md](.github/copilot-instructions.md) file
    - Change your [name](.github/copilot-instructions.md#copilot-chat-user)
    - Read the file to understand what **Copilot Chat** already knows about your workspace 
    - How-to extend the file: [Use custom instructions in VS Code](https://code.visualstudio.com/docs/copilot/customization/custom-instructions)
    - ⚠️ Warning: Bad instructions can turn your AI from Einstein into a confused rubber duck 🦆
- Remove placeholder files from repo
    ```bash
    git rm --cached Tickets/my-ticket.md
    git rm --cached Tickets/ToDo.md
    git rm -m "Remove volatile files from repository"
    git push
    ```
- Understand setting: [Commit Message Generation](vscode://settings/github.copilot.chat.commitMessageGeneration.instructions)
    - Commit your changes and use Copilot to generate the commit message


## Project Files

| File | Purpose |
|------|---------------------|
| `.github/copilot-instructions.md` | GitHub Copilot repository custom instructions |
| `.github/copilot-instructions.symlink.md` | `copilot-instructions.md` is of file type `Instructions` and cannot use the `Markdown` preview - this file can  |
| `.idea/.gitignore` | Official Git ignore file by JetBrains for the `.idea` folder |
| `.gitignore` | Git ignore for the Developer Workspace |
| `.vscode/extensions.json` | VS Code workspace recommended extensions |
| `.vscode/launch.json` | VS Code workspace debug configuration |
| `.vscode/settings.json` | VS Code workspace settings |
| `.vscode/tasks.json` | VS Code workspace tasks |
| `CHANGELOG.md` | A changelog for the **SiteFusion User Workspace** template repository |
| `LICENSE` | MIT license for the **SiteFusion User Workspace** template repository |
| `README.md` | Project documentation and setup instructions |
