# MCC One for Windows

MCC One gives your AI agents a shared local memory. Save a project decision and its reason, then ask another connected agent to pick up the work. You can inspect the saved record and its source in **Memories**.

[Download the Windows x64 installer](https://github.com/sflx95/MCC-One/releases/download/v0.33.40/MCC-One-Setup.exe) · [Screenshots and walkthrough](https://sflx-works.pages.dev/mcc-one/) · [Release files and checksum](https://github.com/sflx95/MCC-One/releases/tag/v0.33.40)

This repository distributes the Windows installer and guide. The automatic GitHub source archives do not contain the application.

## Get started

1. Allow at least 1.4 GB of free space. Run **MCC-One-Setup.exe**. It installs per Windows user and may download missing Microsoft runtimes.
2. Choose a project folder or leave it blank for a new workspace. Leave the starter library unchecked for **memory only**, or check **Include 8 skills and 22 plugins for review**. Choose **Install and open**.
3. In **Agent Connections**, check the project, choose an installed agent you trust, click **Connect**, then **Test**. Restart the agent if needed. Codex, Claude Code, Gemini CLI, OpenCode, Antigravity and Hermes require their own installations. Setup can also connect Codex if you opt in.
4. Ask the agent to “Remember in MCC that Atlas allows guest checkout to reduce drop-off on phones.” Review any pending item. In a new chat ask “What did we decide about Atlas checkout, and why? Check MCC and cite the source.” Confirm the answer against **Memories**.

## Skills and plugins

The optional library contains 30 top-level packages, including skills inside plugins and alternate plugin manifests. MCC lists 89 review items in this version. In **Skills & Plugins** inspect the entries, then approve only those you trust. Importing instructions does not run plugins, install host dependencies, or sign you into external services.

For your own packages use **MCC One Tools → Open extensions folder**. Add a folder with a SKILL.md or supported plugin manifest. Select **Stage skills for review**. See Guide.txt for an example and backup instructions.

## Privacy and verification

Fresh installations start without anyone else's memories, agent grants or account settings. The local embedding model is included. Native agent connections can read approved shared memory across projects. Writes are scoped to the authorized project. For strict read separation use separate Windows accounts. A hosted agent may send recalled text to its provider. Never share your installed Data folder.

The installer is unsigned. Compare `Get-FileHash .\MCC-One-Setup.exe -Algorithm SHA256` in PowerShell with SHA256.txt on the release. A matching hash checks file integrity. Third-party components retain their own licenses.

