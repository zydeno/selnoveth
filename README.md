# Selnoveth

Selnoveth is a Claude Code plugin that reviews an Android project against a dated snapshot of selected Google Play policy rules and their deadlines before a release. It reads the project's manifests, build files and source, and reports which permissions and features need a Play Console declaration, which break a rule already in force, and which change after your release date and when.

The rules come from a table bundled with the plugin, dated in its heading (currently 2026-12-08). The table lists target API minimums by form factor, the 2027 changes to call log, contacts, location, geofencing foreground services, local network access and AppFunctions, subscription disclosure rules, and long-standing rules such as foreground service types, background location, user-generated content and account deletion. Each finding cites the rule number and the official Google pages it comes from, so you can verify it.

The review covers selected Play policies only. It does not replace Play Console, Google's review or legal advice, and it never states that an app complies.

## Install

Once published, use the dedicated Selnoveth repository. Its repository root is the plugin root and contains `.claude-plugin/marketplace.json`, with the plugin source set to `./`.

```text
/plugin marketplace add https://github.com/zydeno/selnoveth.git
/plugin install selnoveth@zydeno
```

## Before you run it

1. Run `/selnoveth:check` by itself in a local Claude Code session opened at the project root, and make the local project your only working directory. Provide any known release date and audience with the invocation.
2. Use a permission mode that asks before actions (not auto-accept or bypass mode). Before running the command, use `/permissions` and your session settings to check for rules that can allow reads outside the project without asking, including an unscoped `Read` rule. Use a session without those approvals or a trusted profile with `permissions.blockReadsOutsideWorkingDirectories` enabled and verified on your client (see the Claude Code settings documentation). Decline any request to read outside the project.
3. Use a Claude Code version on which the skill's tool restrictions have been verified; this release was verified on Claude Code 2.1.301 on Windows.
4. If you cannot meet these conditions, provide redacted excerpts in a trusted session and expect partial coverage.
5. To continue file inspection after a follow-up message, run the command again.

For a repository you do not trust, start a fresh session in a local copy under trusted parent directories. Leave out repository-supplied .claude/ directories, CLAUDE.md, CLAUDE.local.md, AGENTS.md and .mcp.json throughout the copy. Leave out linked paths and credentials. Use only plugins, integrations and session configuration that you trust. Claude Code can load project instructions, imports, settings and hooks before this command runs or as it reads subdirectories. If you cannot prepare that workspace, share only redacted excerpts in a trusted session and expect partial coverage.

This skill uses your existing Claude Code session. Selected source excerpts, file paths and tool results become part of the session context sent to your configured Claude model provider for processing and may be retained by that provider or kept in local session history under the applicable settings and policy. The review skips web lookups. Omitting a secret from the report cannot remove it from context already processed. Review only material you are authorized to share with your configured provider. Keep credentials and sensitive files out of the review input, and provide redacted excerpts when necessary.

## Use

```text
/selnoveth:check Release on 2027-02-10, audience 18+, module app, release variant.
```

If you do not give a release date, the review proceeds with "release date unknown": it reports rules already in force, marks release-dependent conclusions "Check manually", and asks for the date at the end so you can run it again. You can also name a local file that holds the release date and audience; the same file rules apply to it, and the review cites the file and field it used. Without a release date, rules count as in force from the snapshot date or the current date that Claude Code provides, whichever is later.

Flutter projects usually take `targetSdk` from the Flutter SDK (`flutter.targetSdkVersion`); the review reports it as unknown unless you state it. If you already built the release variant, you can paste the text of the merged manifest (for example from `app/build/intermediates/merged_manifest/release/`) to reduce partial coverage; redact any sensitive values first. The review never builds it for you.

## What it does and touches

The skill is designed to be read only: it is instructed to use only file reading and searching and never to build your project or run Gradle, npm, Expo or tests, and it asks Claude Code to remove shell, file editing, agents, web, connectors and background tools for the turn in which you invoke it. It is instructed to skip signing files, keystores, `.env` files, `google-services.json`, `local.properties`, `gradle.properties`, `.git/`, `.claude/` and similar credential files, not to repeat a secret value in the report and to write no files. These are instructions to an AI model, not a technical lock.

The published plugin package has no scripts, hooks, MCP servers or dependencies: only text files and icons.

Not covered in this version: photo and video permissions, exact alarms, full-screen intents, `REQUEST_INSTALL_PACKAGES`, VPN services, Health Connect, alternative billing, Deceptive Behavior and the Families Ads SDK program. If the project shows signals for them, the report names them under "Not covered".

## Read the report

The report has fixed sections: Context; four groups of findings (Violation, Needs a Play Console declaration, Coming after release within six months of the release date, Check manually); a Play Console checklist that is not counted as findings (declarations, Data safety, Advertising ID answer, App access, trader status); rules checked that do not apply, with reasons; what was not covered; open questions, if any; and a summary with counts. A finding lists the rule, files, evidence, deadline, a concrete fix, a confidence level and the official sources. If build-time plugins add permissions (Expo, Flutter, library manifests) and no merged manifest is available, the review is marked partial.

If the bundled table is more than 90 days old, or a deadline in it has passed since the snapshot, the report says so (this depends on the current date that Claude Code provides). Update the plugin to get the newest table.

Not affiliated with or endorsed by Google. Google Play and Android are trademarks of Google LLC.
