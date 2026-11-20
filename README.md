# Flash Cut AI — Windows downloads

Official installer and signed-update feed for Flash Cut AI. This repository contains release files and public update metadata; it does not contain the application source project or developer account data.

## Download

Get the Windows x64 installer from [Releases](https://github.com/mohokaif78-spec/flashcut-ai-releases/releases).

The current release is an unsigned beta. Actual installation and editing acceptance tests on Windows Premiere are still pending. The CEP manifest is limited to Premiere 2024–2026; version compatibility has not been certified.

## Install

1. Finish your edit and close Premiere.
2. Run the EXE installer.
3. Open **Start → Flash Cut AI → Connect Codex** or **Connect Claude**, and sign in to your own account.
4. Restart Premiere and open **Window → Extensions → Flash Cut AI**.

The installer includes the local speech and media tools. First-use browser provisioning and AI account access need an Internet connection. Your AI account/subscription is separate.

## Updates

Version 0.6.1 and later connect to the official signed update feed. When a newer release is offered, the plugin shows an update popup. Download progress is shown inside Premiere. After verification, choose Install, finish editing and close Premiere; the Windows installer opens automatically after Premiere exits.

An older 0.6.0 beta with no server configured needs this connected release installed manually once. Chats, source footage and project assets remain separate from application updates.

[Update feed](https://mohokaif78-spec.github.io/flashcut-ai-releases/latest.json)

The signed update manifest authenticates releases; it is separate from Windows Authenticode signing. This beta may show Windows security prompts.
