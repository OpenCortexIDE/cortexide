# Remote SSH

CortexIDE uses the built-in Open Remote - SSH extension to install a remote server on the target machine.

## What the client downloads

The remote server archive is resolved in this order:

1. `remote.SSH.serverDownloadUrlTemplate`, if the user set it
2. `serverDownloadUrlTemplate` from `product.json`
3. the built-in default, which points at `OpenCortexIDE/cortexide-binaries`

The expected asset name is:

```
cortexide-reh-<os>-<arch>-<version>.tar.gz
```

Example for Linux x64 and release `1.118.10001`:

```
https://github.com/OpenCortexIDE/cortexide-binaries/releases/download/1.118.10001/cortexide-reh-linux-x64-1.118.10001.tar.gz
```

## Linux requirements

- The remote host must allow TCP forwarding (`AllowTcpForwarding yes` in `sshd`).
- The matching Linux REH tarball must exist on the same `cortexide-binaries` release as the desktop build.
- The product version string must stay intact. A value such as `1.99.30.0.2` must not be rewritten to `1.99.30..2`.
- The built-in extension must be the real Open Remote - SSH implementation, with `resolvers` enabled for `cortexide.open-remote-ssh`.

## What was broken

Remote SSH failed for several independent reasons:

1. `patches/version-0-release.patch` in `cortexide-builder` rewrote `vscode.version` with `initData.version.replace(/\.0+/g, '.')`. That turned `1.99.30.0.2` into `1.99.30..2`, so the download URL and the JSON language service both used a version that does not exist.
2. The built-in extension default for `remote.SSH.serverDownloadUrlTemplate` pointed at `https://github.com/cortexide/cortexide/releases/...`. The resolver read that default even when `product.json` had a different template, so the client requested a missing repository.
3. `patches/add-remote-url.patch` still targeted the old `gulpfile.vscode.js` / `gulpfile.reh.js` files. Current sources use `.ts`, the patch failed, and builder patch failures are non-fatal. Release `1.118.10001` therefore shipped without `serverDownloadUrlTemplate`.
4. Current `main` replaced the real Open Remote - SSH sources with a stub. Release `1.118.10001` shipped a 7654-byte `dist/extension.js` that cannot install a remote server.
5. Linux REH archives were never published. The latest `cortexide-binaries` release has desktop Linux packages and Windows REH only. `package_reh.sh` could skip a missing REH directory and still exit 0, and `release.sh` could publish with an empty `assets/` directory.

## What this change does

In `cortexide`:

- restore the Open Remote - SSH sources used by the 1.99 build
- point the extension default URL at `OpenCortexIDE/cortexide-binaries`
- add `serverDownloadUrlTemplate` to `product.json`
- enable `resolvers` and `contribViewsRemote` for `cortexide.open-remote-ssh`
- use a user-set download URL only when the setting is actually configured, so the package default no longer overrides `product.json`

In `cortexide-builder`:

- stop rewriting `vscode.version`
- write `serverDownloadUrlTemplate` in `prepare_vscode.sh`
- update `add-remote-url.patch` to the current `.ts` gulpfiles
- fail the Linux REH job when extension compile, the REH directory, or the REH archive is missing
- fail `release.sh` when `assets/` has no payload files

## Build notes

The Linux REH is produced by `cortexide-builder` (`build/linux/package_reh.sh`) and published to `OpenCortexIDE/cortexide-binaries`. A successful desktop Linux job is not enough: the REH job must also archive and upload `cortexide-reh-linux-*`.

Until a release includes those Linux REH assets, Remote SSH still fails with 404 even after the client-side fixes land.
