# Tightener Documentation Index

This wiki is the map. The detailed notes live across `TightenerDocs`, per-project `README` files, and per-project `Tightener_Overview_*.md` files.

Some project docs are private. The public wiki can point to the existence and purpose of those projects, but private implementation, build, deployment, registry, licensing, and secrets details should stay in private project documentation.

## Wiki Pages

- [Home](Home)
- [What is Tightener?](What-is-Tightener%3F)
- [Tightener Architecture](Tightener-Architecture)
- [Tightener Repository and Component Roadmap](Tightener-Repository)
- [TQL](TQL)
- [Installing](Installing)
- [Removing](Removing)
- [Configuring](Configuring)
- [config.ini](config-ini)
- [Commands](Commands)
- [Command Line Switches](Tightener-Command-Line-Switches)
- [Environment and System Info](Environment-and-System-Info)
- [Cookbook](Cookbook)

## Canonical Docs In The Workspace

- `TightenerDocs/OVERVIEW.md`: broad repository/build overview.
- `TightenerDocs/TQL_Master.md`: working master document for TQL philosophy, syntax, quirks, and roadmap.
- `TightenerDocs/CurrentRelease/README.md`: release-facing docs.
- `TightenerDocs/CurrentRelease/SampleScripts`: sample `.tql`, `.jsx`, and `.idjs` scripts.
- `TightenerDocs/Tightener_CooperativeMultiThreading.md`: cooperative threading/task architecture.
- `TightenerDocs/Tightener_CommandLineTools.md`: command-line tooling.
- `TightenerDocs/RELEASE_TESTING_SYSTEM.md`: release testing system.
- `Tightener/Docs`: implementation notes for the core runtime.
- `InDesignTightener/Docs`: InDesign SDK/update notes.

## Per-Project Overview Files

Many top-level projects have a `Tightener_Overview_*.md` file. These are useful as quick project briefs:

- `Tightener/Tightener_Overview_Tightener.md`
- `InDesignTightener/Tightener_Overview_InDesignTightener.md`
- `TightenerDLL/Tightener_Overview_TightenerDLL.md`
- `TightenerGW/Tightener_Overview_TightenerGW.md`
- `PluginInstaller/Tightener_Overview_PluginInstaller.md`
- `TightenerRegistry/Tightener_Overview_TightenerRegistry.md`
- `ActivePageItems/Tightener_Overview_ActivePageItems.md`
- `CRDT_ES/Tightener_Overview_CRDT_ES.md`
- `CRDT_UXP/Tightener_Overview_CRDT_UXP.md`
- `TextExporter5/Tightener_Overview_TextExporter5.md`
- `TextExporter6/Tightener_Overview_TextExporter6.md`
- `SizeLabels/Tightener_Overview_SizeLabels.md`
- `SmokeWordStacks/Tightener_Overview_SmokeWordStacks.md`
- `StringsAttached/Tightener_Overview_StringsAttached.md`
- `Swimmer/Tightener_Overview_Swimmer.md`
- `TableAxe/README.txt`
- `Crawler/README.txt`

## Documentation Rules Of Thumb

- Use this wiki for navigation and conceptual orientation.
- Use per-project overview files for ownership, purpose, and build surface.
- Use `TightenerDocs/CurrentRelease` for release-user examples and sample scripts.
- Keep TQL language design in `TightenerDocs/TQL_Master.md`; mirror stable summaries into [TQL](TQL).
- Mark speculative or inferred behavior explicitly.
- For private repositories, document only the public role and say that details are in private docs.
- Do not expose private repository URLs, internal hostnames, credentials, signing/deployment procedures, or source-level private implementation details.
