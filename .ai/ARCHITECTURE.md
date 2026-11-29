# Architecture map

See [working practices](WAYS_OF_WORKING.md), [code style](CODE_STYLE.md), and the [README](../README.md) for related guidance.

## Scope and entry points

MiroExporter is a Haxe command-line application compiled to a native C++ executable with hxcpp. It extracts Miro `.rtb` ZIP archives, preserves their raw contents, produces a structured offline export, and can expose stored exports through an interactive browser UI.

- `src/MiroExporter.hx` is the compiled main class. It creates `MiroExporterApp`, initializes it, and dispatches command-line arguments.
- `src/miroexporter/MiroExporterApp.hx` owns the `extract`, `interactive`, `install`, `uninstall`, `version`, and help command entry points.
- `extract <file.rtb>` invokes the export pipeline directly.
- `interactive` starts the HTTP UI on port 1337 and opens it in the default browser. The implementation binds the server to `0.0.0.0`; treat HTTP routes as external input boundaries even though the UI uses a localhost URL.
- `install` and `uninstall` invoke `sudo` commands and manage fixed Linux system paths. They are separate from export persistence.

The README reports testing only on Ubuntu/Debian systems. Release automation builds on Ubuntu 22.04. Browser and folder-opening branches exist for Linux, macOS, and Windows, but their presence does not establish tested or supported releases for those platforms.

## Code locations

- `src/miroexporter/exporter/` owns archive extraction, output paths, raw JSON parsing, supported-resource copying, metadata manifests, and offline summary rendering.
- `src/miroexporter/http/` adapts the underlying web server, registers routes, parses requests, and sends responses.
- `src/miroexporter/http/routes/` contains the interactive UI, upload, file-serving, export deletion, folder-opening, heartbeat, and disconnect endpoints.
- `src/miroexporter/interactive/` owns workspace discovery, export-key resolution, transient latest-export state, browser session tracking, and server startup.
- `src/hx_webserver/` contains repository-local implementations of `hx_webserver.HTTPServer` and `hx_webserver.HTTPRequest`. Other types, including `HTTPUtils`, come from the `hx_webserver` haxelib. Changes must account for this combined local and external package surface.
- `src/import.hx` imports the global logging macros supplied by `hx-logging-manager` for the build.
- `src/miroexporter/EmbeddedAssetsMacro.hx` embeds `resources/icon.png` at compile time; `VersionInfoMacro.hx` embeds the `app_version` define or falls back to `dev`.
- `tools/install.sh` downloads the latest release and invokes the executable's installer on Debian-family Linux.
- `.github/workflows/release.yml` is the manual release pipeline.

## Calls and ownership

### Export flow

`MiroExporterApp` validates the command and `.rtb` path, then `Exporter` coordinates the pipeline:

1. `ExportPaths` derives an output directory beside the input archive.
2. `DirectoryPreparer.recreateEmptyDirectory` deletes any existing output at that path before recreating it. Treat output-path changes as destructive and validate their derivation carefully.
3. `RtbArchiveExtractor` reads ZIP entries into `<output>/rawdata`.
4. `StructuredResourceExporter` reads `resources.json` and copies supported PNG, JPG, SVG, and MP4 resources into `<output>/exported/resources`.
5. `BoardInfoExporter` and `ResourceManifestExporter` write `board-info.json` and `resource-manifest.json`.
6. `OfflineHtmlExporter` uses `OfflineSummaryPageRenderer` to write `<output>/exported/index.html`.

The raw archive, parsed JSON, resource names, ZIP entry names, and uploaded content are untrusted boundaries. Preserve or strengthen path-containment checks, filename handling, JSON validation, and error handling when changing these flows. Do not assume a `.rtb` extension proves archive validity. Exceptions generally propagate to the command boundary; `UploadRoute` catches processing failures and returns an HTTP error.

### Interactive flow and persistence

- `AppPaths` uses `$HOME/MiroExporter`, falling back to the current working directory when `HOME` is absent. Interactive uploads and generated exports persist beneath `interactive_uploads` in that workspace.
- `UploadRoute` accepts JSON containing a filename and base64 archive, sanitizes the filename to its final path component, saves it, and runs the same exporter.
- `InteractiveExportRepository` recursively discovers directories containing both manifest files. Export keys are workspace-relative and resolution enforces workspace containment.
- `FileRoute` separately enforces containment before serving a file. Preserve both repository-level and file-level boundary checks.
- `DeleteExportRoute` removes the generated export directory and its adjacent uploaded `.rtb` file. It is an irreversible filesystem boundary.
- `OpenResourcesFolderRoute` and `InteractiveUI` construct platform shell commands to open folders or URLs. Treat interpolated command arguments as command-execution boundaries.
- `InteractiveSessionTracker` owns an in-memory, mutex-protected heartbeat map and a watchdog thread. Browser clients send five-second heartbeats; expired or disconnected sessions allow the process to exit after the configured grace periods. No session state survives process exit.
- The HTTP server accepts clients on worker threads. Preserve synchronization for shared mutable state and ensure sockets, files, and mutexes are released on every relevant path.

HTML, CSS, and JavaScript are generated from Haxe string builders in `OfflineSummaryPageRenderer.hx`, `IndexRoute.hx`, and `InteractiveSessionClientScriptBuilder.hx`. Escape archive-derived values according to their HTML, URL, JSON, or JavaScript context.

## Build and packaging

`build.hxml` is the authoritative local build entry point. It:

- adds `hx-logging-manager` and `hx_webserver`;
- compiles sources from `src` with `MiroExporter` as the main class;
- targets C++ under `build/cpp` with standard dead-code elimination; and
- moves the extensionless native output into `bin`.

The release workflow pins Haxe 4.3.6, installs `hxcpp` and `hx_webserver` from haxelib, installs `hx-logging-manager` from its Git repository, passes the requested tag as `app_version`, verifies `bin/MiroExporter`, and publishes that binary in a GitHub release. The repository has no dependency lockfile, so dependency resolution is not reproducibly pinned beyond the Haxe version and logging repository URL.

The compiled binary requires `resources/icon.png` during compilation because the installer icon is embedded by a macro. Installation writes:

- `/usr/local/bin/MiroExporter`;
- `/usr/local/share/icons/hicolor/256x256/apps/miroexporter.png`; and
- `/usr/share/applications/miroexporter.desktop`.

`tools/install.sh` requires a Debian-family Linux environment and `curl`; it downloads the latest GitHub release to a temporary directory and runs `MiroExporter install`. Builds, installer execution, releases, and deployment require explicit permission under [working practices](WAYS_OF_WORKING.md).

## Validation and extension

No automated test files, test framework configuration, or dedicated lint/format configuration are present. The release workflow verifies only that the expected binary was produced. Static inspection does not verify compilation, archive compatibility, HTTP behaviour, platform commands, installation, concurrency, or runtime safety.

When extending the project:

- Add a CLI command through `MiroExporterApp` and update its help plus the README where user-facing behaviour changes.
- Add an HTTP endpoint as a `Route` subclass, register it in `InteractiveUI`, and update generated client code if applicable. Preserve route uniqueness and external-input validation.
- Add a supported resource format in `StructuredResourceExporter`, including extension acceptance, category, MIME type, manifest behaviour, and renderer preview handling.
- Change export structure through `ExportPaths` and all readers, routes, manifests, deletion logic, and documentation that consume that structure.
- Change embedded assets or versioning through their macro classes and the corresponding build/release inputs.
- Change dependencies in both `build.hxml` and the release workflow as applicable; account for repository-local `hx_webserver` overrides.

Keep coding standards in [CODE_STYLE.md](CODE_STYLE.md) and execution permissions in [WAYS_OF_WORKING.md](WAYS_OF_WORKING.md).
