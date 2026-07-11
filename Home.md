# TightenerComponents Wiki

TightenerComponents is a working folder made of many related repositories. Treat this wiki as the roadmap: it explains what each subproject is for, how the pieces fit together, and where to start when you need to build, debug, release, or extend the system.

Some repositories and operational notes are private, either on glueco.de or in private GitHub repositories. Public-facing documentation may name those components and explain their role in the ecosystem, but implementation details, credentials, internal hostnames, deployment recipes, and unreleased source-level behavior belong in private documentation.

## Start Here

- [What is Tightener?](What-is-Tightener%3F)
- [Tightener Architecture](Tightener-Architecture)
- [Tightener Repository and Component Roadmap](Tightener-Repository)
- [Tightener Documentation Index](Tightener-Docs)
- [TQL](TQL)

## Core Platform

- `Tightener`: C++ core, task system, message model, TQL parser/evaluator, services, coordinators, pipes, logging, serializers.
- `InDesignTightener`: native InDesign host adapter; embeds Tightener/TQL in InDesign and exposes the InDesign object model.
- `TightenerDLL`: shared library bridge for ExtendScript/ExternalObject-style integrations.
- `TightenerGW`: gateway/switchboard process for local and remote Tightener node messaging.
- `TightenerExternalLibs`: curated third-party C/C++ dependencies used by the core builds.

## Developer and Runtime Surfaces

- `TightenerDocs`: release docs, sample scripts, current release payloads, engineering notes.
- `TightenerDocs.wiki`: this roadmap/wiki.
- `TightenerPython`: Python-facing Tightener work.
- `XojoTightener`: Xojo bindings, command-line tools, UI helpers, IDE communication.
- `CRDT_ES`: Creative Developer Tools for ExtendScript.
- `CRDT_UXP`: Creative Developer Tools for UXP.
- `easyScript`: CEP starter/developer framework.
- `ExtendPyScript`: exploratory Python-in-ExtendScript direction.

## Products and Packages

- Native InDesign plug-ins: `ActivePageItems`, `Color2Gray`, `Sudoku`.
- Scripted InDesign tools/packages: `Crawler`, `SizeLabels`, `SmokeWordStacks`, `StringsAttached`, `Swimmer`, `TableAxe`, `JSXGetURL`.
- Text export and panel products: `TextExporter5`, `TextExporter6`.
- Packaging/distribution: `PluginInstaller`, `Store`, `TightenerMainSite`, `TightenerRegistry`.

## Operations

- [Installing](Installing)
- [Removing](Removing)
- [Configuring](Configuring)
- [config.ini](config-ini)
- [Commands](Commands)
- [Command Line Switches](Tightener-Command-Line-Switches)
- [Environment and System Info](Environment-and-System-Info)
- [Cookbook](Cookbook)

## Public/Private Boundary

- Public wiki pages should describe what a component is and how it relates to the system.
- Private code, private build/deployment mechanics, secrets handling, internal infrastructure, and unreleased product internals should be referred to as "documented in private project docs".
- Do not publish credentials, hostnames, private repository URLs, signing details, registry schemas, or private source excerpts here.

## Important Working Docs Outside This Wiki

- [TightenerDocs/OVERVIEW.md](../TightenerDocs/OVERVIEW.md)
- [TQL Master Document](../TightenerDocs/TQL_Master.md)
- [Tightener Cooperative Multi-Threading](../TightenerDocs/Tightener_CooperativeMultiThreading.md)
- [Current Release Sample Scripts](../TightenerDocs/CurrentRelease/SampleScripts)
