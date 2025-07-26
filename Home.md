Semantic Tagging Plugin – Wiki

Welcome to the official wiki for the Semantic Tagging VSCode Plugin by Coscatech.

This wiki will help you get started, understand the architecture, contribute to the codebase, and track roadmap milestones.

🚀 Getting Started

1. Installation

You can install the plugin by downloading the .vsix file from the [Releases](https://github.com/coscatech/semantic-tagging-vscode/releases) page and loading it into VSCode:

Go to Extensions Panel → Click the ... menu → Install from VSIX

Alternatively, clone and run locally:

git clone https://github.com/coscatech/semantic-tagging-vscode.git
cd semantic-tagging-vscode
npm install
code .

Then press F5 in VSCode to launch a development host window.

2. First Launch

On first use, you’ll be asked if you want to share anonymized telemetry. This is opt-in only and helps improve the plugin.

🔍 How It Works

The plugin activates on JavaScript/TypeScript files.

It scans for semantic cues (e.g., fetch, console.log) and maps them to tags like Network Call, Debug Statement.

These tags are shown via info messages, and (if consented) sent to PostHog for usage tracking.

🧩 Plugin Architecture

src/extension.ts: Main entry point

sendTelemetry: Sends PostHog events if consented

tagCode: Scans and generates tags

Future versions will decouple the tagging logic into a reusable library (NPM/WASM) for use across IDEs.

📈 Telemetry with Consent

We use PostHog to collect anonymized, opt-in usage data:

Events: Tagging usage, language context, file length

Identifiers: machineId, OS (anonymized)

You can reset or revoke telemetry at any time by clearing global state or reinstalling the plugin.

🤝 Contributing

Want to add new tags, improve detection, or support another IDE like Zed/Kiro? Open an issue or PR.

We welcome:

Tagging logic contributions

UI overlay and sidebar suggestions

Porting help for other editors

📌 Roadmap (Preview)

AST-based semantic parsing

Git-aware tag history

Zed/Kiro plugin adapters

Tag overlays in-editor

Developer dashboards via PostHog

🧾 License

MIT License © 2025 Coscatech