# Tightener Repository and Component Roadmap

`TightenerComponents` is not a single monorepo. It is a collation folder containing many separate repositories that together make the Tightener ecosystem.

Some of these repositories are private, hosted either on glueco.de or in private GitHub repositories. This roadmap may name them and describe their role, but it should not publish private source details, private repository locations, credentials, internal deployment mechanics, registry schemas, signing procedures, or unreleased product internals.

The ecosystem has four big layers:

1. Core runtime and node communication.
2. Host adapters and language/tool bridges.
3. Product packages for InDesign and other creative workflows.
4. Build, release, registry, store, and documentation infrastructure.

## Core Runtime

### `Tightener`

The core C++ framework. It contains the TQL parser/evaluator, object model, cooperative task system, messages, services, event handling, serializers, coordinators, pipes, logging, utilities, and tests.

Important areas:

- `TghParser`: TQL object model, expressions, lvalues, scopes, stored values.
- `TghTask`: cooperative task execution and yielding work units.
- `TghCoordinator`: local coordination and exclusive-access/thread-guard mechanics.
- `TghMessage`, `TghService`, `TghEvent`, `TghData`: communication and service model.
- `BuildScripts`: cross-platform build/release orchestration.
- `Docs`: implementation notes and testing docs.

### `TightenerExternalLibs`

Curated external C/C++ dependencies used by Tightener builds, including OpenSSL, cURL, zlib, Boost, editline, and JDK-related assets. Build this before full platform builds when dependencies change.

### `TightenerGW`

Gateway process for the Tightener network. It acts as a switchboard for local/remote node traffic and is the natural place for routing, process management, and service discovery glue.

### `TightenerDLL`

Shared library bridge for Adobe ExtendScript-style integration. It exposes native Tightener/system functionality to scripting environments that cannot do that work themselves.

## Host Adapters

### `InDesignTightener`

Native InDesign integration. It embeds Tightener into InDesign, registers services with the InDesign SDK, implements the TQL script engine, and exposes InDesign object model nodes to TQL.

### `ActivePageItems`

Native InDesign plug-in that extends page items with active behavior, event handling, and attached persistent/transient data. It is both a product and an important example of scriptable InDesign DOM extension.

### `XojoTightener`

Xojo bindings and tools, including UI, command-line gateway pieces, and IDE communication helpers.

### `TightenerPython`

Python-facing Tightener work: migration notes, module configuration, quick references, and Python package material.

## TQL and Script Samples

TQL is documented in [TQL](TQL) and the fuller [TQL Master Document](../TightenerDocs/TQL_Master.md).

Current sample scripts live in `TightenerDocs/CurrentRelease/SampleScripts`. They cover local/remote access, InDesign interaction, PDF generation, pings, sysinfo, license checks, TQL/ExtendScript/UXP bridges, and regression-style scenarios.

Representative samples:

- `hello.tql`, `hello.jsx`, `hello.idjs`
- `idMakePDF.tql`, `idMakePDF.jsx`, `localMakePDF.tql`, `rt_makePDF.tql`
- `localAccessInDesignAppName.tql`, `remoteAccessInDesignAppName.tql`
- `rt_localPingInDesign.tql`, `rt_remotePingInDesign.tql`
- `parallelScript.tql`
- `callExtendScriptFromUXPScript.idjs`

## Developer Tooling

### `CRDT_ES`

Creative Developer Tools for ExtendScript. Provides helper APIs, packaging/runtime support, TQL integration, and licensing hooks for ExtendScript-based workflows.

### `CRDT_UXP`

UXP counterpart to CRDT_ES. Targets modern Adobe UXP extension development with async APIs and Tightener ecosystem integration.

### `easyScript`

CEP development starter/framework. It provides templates, helper scripts, packaging/debugging support, and configuration tooling for building CEP panels with fewer external dependencies.

### `ExtendPyScript`

Exploratory/partially documented direction for embedding Python into ExtendScript-accessible native libraries, allowing Python automation while preserving access to host DOM objects.

### `JSXGetURL`

ExtendScript utility for HTTP/HTTPS/SFTP transfers, using native/libcurl capabilities where ExtendScript's own networking is too limited.

## Products and End-User Packages

### Native InDesign Plug-ins

- `Color2Gray`: non-destructive grayscale rendering for placed images.
- `Sudoku`: InDesign Sudoku puzzle generator.
- `ActivePageItems`: active page item/event/data plug-in, also listed above as host infrastructure.

### Scripted InDesign Tools

- `Crawler`: InDesign-to-Markdown conversion infrastructure, including ID2MD packaging and metadata helper workflows.
- `SizeLabels`: adds size labels to frames in InDesign documents.
- `SmokeWordStacks`: scans text for stacked words/letters/hyphenations and marks them.
- `StringsAttached`: scripted InDesign product in the Tightener package family.
- `Swimmer`: swaps configured text patterns with small images and back.
- `TableAxe`: table splitting/joining tool for InDesign.

### Text Exporters

- `TextExporter5`: CEP-based text export extension.
- `TextExporter6`: newer successor, UXP-oriented/in progress.

## Packaging, Licensing, Store, Registry

### `PluginInstaller`

Cross-platform Xojo application for installing `.tpkg` packages, managing activation/licensing, browsing store catalogs, and helping developers package products.

### `Store`

Store/catalog web application for product discovery and distribution workflows. Implementation and deployment details are private.

### `TightenerMainSite`

Website/backend project for the public Tightener/Rorohiko web presence.

### `TightenerRegistry`

Registry service for Tightener network/service discovery and licensing-related records. Implementation, schema, deployment, and operational details are private.

### Private secrets repository

Private secrets and signing material used by build/release automation. Public docs should only state that private operational documentation exists.

### `TightenerVMs`

Build VM setup notes and scripts, especially for Linux/Windows build workers coordinated from macOS.

## Legacy, Support, and Miscellaneous

- `ucf`: Adobe UCF packaging/signing toolkit support.
- `IDTideChart`: product/project repository; see local README and releases.
- `GryperLink`: Creative Developer Tools/ExtendScript package family.
- `TextExporter5`, `easyScript`, and older CEP projects remain important where CEP is still required.

## Build Orientation

The main build is coordinated through `Tightener/BuildScripts`. External libraries are built separately via `TightenerExternalLibs`. Private build-worker setup, signing, deployment, and release credentials are documented in private operations docs.

Typical order:

1. Prepare the private build/release environment when signing or deployment is needed.
2. Build or refresh `TightenerExternalLibs` when native dependencies change.
3. Run the core automated build from `Tightener/BuildScripts`.
4. Build manual product repositories individually where they are not part of the automated core build.
5. Package scripted products as `.tpkg` for PluginInstaller distribution.

More detailed build notes currently live in `TightenerDocs/OVERVIEW.md` and project-specific README/overview files.

## Maintenance Notes

- Keep this page as the folder-level roadmap, not a duplicate of every README.
- Add one sentence here when a new top-level project appears.
- Put deep implementation notes in the relevant project docs.
- Keep private implementation and operations details in private project docs.
- Put user-facing release samples in `TightenerDocs/CurrentRelease`.
- Keep [TQL](TQL) and `TightenerDocs/TQL_Master.md` aligned.
