# Windows Desktop Build

This is the local Windows x64 build path for producing a shareable NSIS desktop
installer from `main`.

## Prerequisites

- Windows host.
- Node.js matching the repo engine. At the time of writing, the root package
  requires Node `^24.13.1`.
- pnpm matching `packageManager` in `package.json`. At the time of writing, this
  is pnpm `10.24.0`.
- Python available as `python` or `python3`. The Electron runtime repair script
  uses Python to extract the downloaded Electron zip on Windows.
- Optional but recommended when GitHub downloads are slow: a local HTTP proxy.

The successful local run used:

```powershell
node -v
pnpm -v
```

## Update Main

Check the worktree before pulling so local changes are not overwritten:

```powershell
git status --short --branch
git fetch origin main
git switch main
git pull --ff-only origin main
```

If `git pull --ff-only` refuses to run because tracked files are modified, either
commit/stash the local changes or inspect them before continuing.

## Configure Proxy

Set these variables in the same PowerShell session when GitHub, Electron, or
electron-builder downloads are unreliable:

```powershell
$env:HTTPS_PROXY='http://127.0.0.1:7897'
$env:HTTP_PROXY='http://127.0.0.1:7897'
$env:ALL_PROXY='http://127.0.0.1:7897'
```

Adjust the port if your local proxy listens somewhere else.

## Install Dependencies

Run a full frozen install:

```powershell
$env:CI='true'
pnpm install --frozen-lockfile --reporter=append-only
```

If pnpm previously stopped while rebuilding `node_modules`, a two-step repair is
usually easier to diagnose:

```powershell
$env:CI='true'
pnpm install --frozen-lockfile --ignore-scripts --reporter=append-only
pnpm rebuild esbuild sharp msgpackr-extract node-pty --reporter=append-only
pnpm install --frozen-lockfile --reporter=append-only
```

The final install must run scripts successfully. In particular, the root
`prepare` script should report that `effect-tsgo patch` succeeded.

## Ensure Electron Runtime

Electron's npm package can be present while the platform runtime is still
missing. Repair it explicitly:

```powershell
pnpm --filter @t3tools/desktop run ensure:electron
```

On Windows, success prints a path like:

```text
D:\coding\t3code\node_modules\.pnpm\electron@41.5.0\node_modules\electron\dist\electron.exe
```

Verify the runtime exists through the desktop package link:

```powershell
Test-Path apps\desktop\node_modules\electron\dist\electron.exe
```

The expected result is `True`.

## Quality Gates

Run the required repo gates before treating the build environment as ready:

```powershell
pnpm exec vp check
pnpm exec vp run typecheck
```

`vp check` may report lint warnings, but it must exit successfully. Typecheck
must exit successfully across all workspaces.

## Build Desktop Inputs

Build the bundled web app, server CLI, and Electron main/preload bundles:

```powershell
pnpm run build:desktop
```

The important outputs are:

- `apps/web/dist`
- `apps/server/dist`
- `apps/desktop/dist-electron`

Run the Electron smoke test after those inputs exist:

```powershell
pnpm run test:desktop-smoke
```

The smoke test launches Electron briefly and fails if startup output contains
fatal module or runtime errors.

## Package Windows x64 Installer

Build an unsigned Windows x64 NSIS installer:

```powershell
pnpm run dist:desktop:win:x64 -- --verbose
```

The command runs `vp run build:desktop`, stages the production app in a temp
directory, installs staged production dependencies, and runs `electron-builder`.

Expected release outputs:

- `release/T3-Code-<version>-x64.exe`
- `release/T3-Code-<version>-x64.exe.blockmap`
- `release/builder-debug.yml`

For the local `0.0.27` run, the installer was:

```text
release/T3-Code-0.0.27-x64.exe
```

You can record a checksum for sharing:

```powershell
(Get-FileHash release\T3-Code-0.0.27-x64.exe -Algorithm SHA256).Hash
```

## Useful Variants

```powershell
pnpm run dist:desktop:win
pnpm run dist:desktop:win:x64
pnpm run dist:desktop:win:arm64
```

Use `-- --skip-build` only when `apps/server/dist`,
`apps/web/dist`, and `apps/desktop/dist-electron` are already current:

```powershell
pnpm run dist:desktop:win:x64 -- --skip-build --verbose
```

Use `-- --keep-stage` when inspecting the staged app contents after packaging:

```powershell
pnpm run dist:desktop:win:x64 -- --keep-stage --verbose
```

## Troubleshooting

- `pnpm install` reports `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`: set
  `$env:CI='true'` and rerun the install.
- `ensure:electron` hangs or Electron runtime is missing: set proxy environment
  variables and rerun `pnpm --filter @t3tools/desktop run ensure:electron`.
- `Cannot find module 'electron'` from the repo root is not a desktop failure by
  itself. Electron is a dependency of `apps/desktop`; verify
  `apps\desktop\node_modules\electron\dist\electron.exe`.
- Windows signing is disabled by default for local builds. Passing `--signed`
  requires the Azure Trusted Signing environment described in
  `docs/reference/scripts.md`.
