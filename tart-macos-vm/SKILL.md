---
name: tart-macos-vm
description: Use when building, testing, launching, or screenshotting a macOS app in a Tart VM so the work stays off the user's screen. Covers creating the VM, starting and resizing it, running commands over SSH, syncing a repo in, and capturing the guest desktop.
---

# Tart macOS VM

Run macOS app work in a headless [Tart](https://tart.run) VM instead of on the user's desktop. `scripts/macvm` in this skill's directory wraps the steps; `macvm` below means that path. The VM is `macdev` unless `MACVM_NAME` is set.

Requires Apple Silicon and `brew install openai/tools/tart`. If Homebrew refuses the `softnet` dependency, run `brew trust --formula openai/tools/softnet`.

## Daily use

```sh
macvm up                                   # boots headless, waits for the desktop
macvm push ~/projects/app                  # git-tracked and untracked, non-ignored files -> ~/src/app
macvm run 'cd ~/src/app && xcodebuild -scheme App -derivedDataPath build CODE_SIGNING_ALLOWED=NO build'
macvm run 'open ~/src/app/build/Build/Products/Debug/App.app'
macvm shot /tmp/app.png                    # then read the PNG
macvm pull src/app/build/logs ./logs
macvm down                                 # frees the VM's RAM
```

`up` returns right away if the VM is already running; `macvm status` shows the state.

`run` takes one quoted string and returns the guest command's exit code. It runs as `admin` over SSH, with Homebrew on PATH and the auto-logged-in desktop session available, so `open` (including `--args`), `screencapture`, and UI tests work. Use `sudo` freely; the password is `admin`.

macOS reopens apps at login, so an old copy of the app may already be running. Quit it before launching: `macvm run 'pkill -x App; sleep 1; open ...'`.

`push` doesn't delete guest files that were removed on the host. Wipe the destination if that matters.

Stop the VM when you're done unless the user wants it kept up.

## First-time setup

```sh
macvm create
```

This clones `ghcr.io/cirruslabs/macos-golden-gate-base` (about 25 GB download), sets 4 vCPU, 8 GB RAM, 80 GB disk, adds `~/.ssh/tart_vm_ed25519`, and copies the host's selected Xcode into the guest. Install project tools afterwards, e.g. `macvm run 'brew install xcodegen'`. Snapshot a good state with `tart clone macdev macdev-template`.

## Sizing and Tart notes

- Resize while stopped: `tart set macdev --cpu 6 --memory 12288`. CPU is shared with the host; RAM the guest touches stays allocated until the VM stops.
- 4 vCPU / 8 GB handles Mac-only app builds and tests. Use 6–8 vCPU / 12–16 GB for the iOS Simulator.
- Grow the disk with `tart set macdev --disk-size N` while stopped; the guest expands its volume on next boot. Shrinking isn't supported.
- Guest macOS can't be newer than the host. At most two macOS VMs run at once.
- Builds run about 1.5–2x slower than on the host with 4 vCPU.
- `tart run --dir name:path:ro` shares a host folder at `/Volumes/My Shared Files/name`, but copying Xcode through it fails on symlinks. Use `push` or tar over SSH instead.
- `tart exec -i` drops long stdin streams; use SSH for large transfers.
- To watch the guest, stop it and run `tart run macdev` with a window, or add `--vnc`.
- Apple Account sign-in in Xcode fails on macOS 27.2 guests. Build with `CODE_SIGNING_ALLOWED=NO`, ad-hoc signing, or an imported certificate. Run `security unlock-keychain` before signing over SSH.
- No USB passthrough, so no physical iOS devices.
