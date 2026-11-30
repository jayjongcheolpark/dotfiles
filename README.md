# dotfiles

Watch the walkthrough: https://youtu.be/5N-okeDdIuI

My personal Mac setup, managed with nix-darwin and home-manager.
One repo, one command, and a fresh Mac ends up configured the same way every time.

## Contributing / Using This Repo

These are my personal dotfiles, shared publicly so people can read them, learn from them, and fork them freely.
Feature requests and pull requests are not accepted here, and PRs are auto-closed.
If you find a bug, please open a GitHub Issue using the bug report template.

## What you get

Running the switch builds:

- System settings (dark mode, key repeat, dock, Finder, trackpad, English + Korean preferred languages, Canadian keyboard + 2-Set Hangul, gksdud Caps Lock to F19, Remote Login/SSH)
- Homebrew apps (casks and CLI tools: asdf, bun, uv, mongosh, mole, sentry-cli, azure-cli, awscli, Claude Code, Codex, Crisp, gksdud, OpenSuperWhisper, Ghostty, Tailscale, …)
- Herdr CLI (official installer to `~/.local/bin/herdr`) plus the herdr-plus plugin
- Nix user packages (ripgrep, fd, fzf, zoxide, jq, lazygit, gh, Neovim, Rust toolchain (`rustc`, `cargo`; `cargo install` binaries in `~/.cargo/bin`), Hack Nerd Font)
- Shell (zsh with autosuggestions/completions, `z` via zoxide, aliases, starship prompt)
- Editor (Neovim config with the rose-pine moon theme)
- Terminal (Ghostty with rose-pine moon, Hack Nerd Font, soft blur; Tailscale via Homebrew)
- Automic Vault (Homebrew tap `automic-vault/isotopes`; arm64-only upstream cask)
- Agent configs (Claude, Codex, opencode all share one AGENTS.md)
- Pi CLI plus Kun's published Pi config: rose-pine-moon theme, local extensions, model overrides, and three pinned third-party packages
- [agent-desktop](https://agent-browser.dev/desktop) CLI plus its Claude Code skills

## Prerequisites

- Apple Silicon Mac, by default (Determinate Nix; `nix.enable = false`).
- Intel Mac: change two things in `configuration.nix`:
  1. `nixpkgs.hostPlatform = "x86_64-darwin";`
  2. `nix.enable = true` (official Nix; Determinate no longer ships `x86_64-darwin`).
  `bootstrap.sh` picks the installer from your CPU automatically.

## Fresh-machine setup

On a brand new Mac, from a bare clone of this repo:

```sh
git clone https://github.com/kunchenguid/dotfiles.git
cd dotfiles
```

Before you run it: review "Make it yours" below.
Change the host label or CPU architecture if needed, and read the Homebrew cleanup warning.
`bootstrap.sh` applies the config to your machine, so do this first.

```sh
./bootstrap.sh
```

`bootstrap.sh` does these things, in order:

1. Installs Nix if it isn't already installed (Determinate on Apple Silicon; official multi-user Nix on Intel Macs).
2. Symlinks this repo to `~/.dotfiles`.
   This has to happen before the first build, because `home.nix` points at config files through `~/.dotfiles`.
3. Checks the `user` configured in `flake.nix` against your actual macOS username, and offers to fix it for you if they differ.
4. Sets aside installer/OS-owned `/etc` files (`nix.conf`, `bashrc`, `zshrc`, `pam.d/sudo_local`) so nix-darwin can manage them on first switch.
5. Restores Nix volume mount config (`synthetic.conf` / `fstab` / `darwin-store`) if a previous installer cleanup removed it.
6. Runs the first `darwin-rebuild switch`.
   It fetches the `darwin-rebuild` tool from the nix-darwin 26.05 release branch, then applies this repo's locked flake config.

After that, `darwin-rebuild` exists and you're on the normal workflow below.

### Validate without applying

Once Nix is installed (`bootstrap.sh` step 1 handles that), you can check that the config builds without touching your system - handy when you have edited something:

```sh
nix flake check --no-build
nix build .#darwinConfigurations.mac.system --dry-run
```

If you renamed the host label in "Make it yours", substitute your label for `mac` in these commands.

## Daily use

Edit the config files in place, then apply:

```sh
./rebuild.sh
```

That's it.
No separate build-and-copy step.

## Make it yours

This repo is mine.
If you clone it, review these before you run `bootstrap.sh`:

- **Username**: run `./bootstrap.sh` (it detects your macOS username and offers to set it) OR change the single `user = "kunchen"` line in `flake.nix`.
  Everything else (`configuration.nix`, `home.nix`, home directory paths) is threaded from that one variable.
- **Host label** `"mac"`, in three places: `flake.nix` (the `darwinConfigurations."mac"` name), `rebuild.sh:5` (the `#mac` at the end of the flake reference), and `bootstrap.sh`'s first-switch command (also `#mac`).
  All three have to match.
- **CPU architecture**, `hostPlatform` in `configuration.nix` (see Prerequisites above).

**Git identity:** this config deliberately does not set your git name or email.
Git will stop your first commit and tell you to set them (`git config --global user.name "Your Name"` and `git config --global user.email you@example.com`).
If you'd rather manage that declaratively, add this back to `home.nix` with your own identity:

```nix
programs.git = {
  enable = true;
  settings.user = {
    name = "Your Name";
    email = "you@example.com";
  };
};
```

**Homebrew cleanup warning:** `configuration.nix` sets `homebrew.onActivation.cleanup = "zap"`.
That means every time you switch, Homebrew removes any package or cask on your machine that isn't listed in the `brews` and `casks` arrays in `configuration.nix`.
If you already have Homebrew stuff installed that isn't in that list, the first switch will uninstall it.
Read through `brews` and `casks` before you run `bootstrap.sh` or `rebuild.sh` for the first time, and add anything you want to keep.

**About `herdr`:** installed with Herdr's native installer, not Homebrew.
`home.nix` `ensureHerdr` runs `curl -fsSL https://herdr.dev/install.sh | sh` on each home-manager switch (idempotent; installs or updates `~/.local/bin/herdr`).
Login shells put `~/.local/bin` ahead of Homebrew so a leftover formula cannot shadow it.
`homebrew.onActivation.cleanup = "zap"` will uninstall the old `herdr` formula on the next switch because it is not in `brews`.
If you don't use herdr, drop `ensureHerdr` and `installHerdrPlugins` from `home.nix`.

**About `asdf`:** also in `brews`. constructease (and `~/.tool-versions`) pin Node/bun/etc via asdf; without the formula listed, `homebrew.onActivation.cleanup = "zap"` uninstalls it on every switch.
Three pieces must all be present or Claude/codex `SessionStart` hooks die with `node: command not found` / `exec: asdf: not found`:

1. **brew `asdf` binary** (`/opt/homebrew/bin/asdf`) — shims run `exec asdf exec …`
2. **`~/.asdf/shims` on PATH** — via `home.sessionPath`, login `profileExtra`, and `/etc/paths.d/40-asdf-shims` (so path_helper / GUI / Claude hooks see it, not only interactive zsh)
3. **`ASDF_DATA_DIR=~/.asdf`** — existing plugins/installs; do not point at the old Intel `~/.asdf-x86`

After a machine migration, `./rebuild.sh` rewrites the paths.d entry and home-manager zprofile; brew reinstalls `asdf` if zap removed it.

**About `claude` (Claude Code CLI):** installed with Anthropic's native installer, not Homebrew.
`home.nix` `ensureClaudeCode` runs `curl -fsSL https://claude.ai/install.sh | bash` on each home-manager switch (idempotent; installs or updates `~/.local/bin/claude`).
Login shells put `~/.local/bin` ahead of Homebrew so a leftover cask cannot shadow it.
`homebrew.onActivation.cleanup = "zap"` will uninstall the old `claude-code` cask on the next switch because it is not in `casks`.
If you don't use Claude Code, drop `ensureClaudeCode` from `home.nix`.
Behavior toggles (`CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING`, `CLAUDE_CODE_DISABLE_AUTO_MEMORY`, `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`, `CLAUDE_CODE_AUTO_COMPACT_WINDOW`) are `home.sessionVariables` in `home.nix`, not `~/.claude/settings.json`, so Claude rewriting that file cannot regress them.

**About `gksdud`:** Korean/English input switching. The cask `codingnoye/tap/gksdud` and the tap `codingnoye/tap` are in `configuration.nix`. Caps Lock is the switch key and sends F19. macOS "Use Caps Lock to switch to and from ABC" is off (`TISRomanSwitchState = 0`), because that Caps Lock action would fire alongside gksdud. Activation does not turn on the old previous/next input-source hotkeys. If hotkey 60 is still the stock chord, activation turns that entry off. gksdud writes the F19 remap itself.

gksdud is self-signed and not notarized. `onActivation.extraFlags` includes `--force`, so every rebuild reinstalls the cask and macOS sets a fresh `com.apple.quarantine` attribute on `/Applications/gksdud.app`. Activation clears that attribute after the Homebrew bundle step, so the first-launch Gatekeeper approval is no longer needed after a rebuild.

Accessibility permission is still required once per machine. System Settings → Privacy & Security → Accessibility, then enable gksdud. Without that permission, the key press does not switch input.

**About `codex` (OpenAI Codex CLI):** the `codex` Homebrew cask is in `configuration.nix` `homebrew.casks`, so nix-darwin installs `/opt/homebrew/bin/codex` on switch.
OpenAI's standalone installer may also put a binary at `~/.local/bin/codex`; that path is on `home.sessionPath`, but brew's `/opt/homebrew/bin` is the reliable install for every shell.
If you don't use Codex, remove `codex` from `casks` and the `co` alias from `home.nix`.

**About `agy` (Google Antigravity CLI):** Gemini CLI's replacement is the `antigravity-cli` Homebrew cask in `configuration.nix` `homebrew.casks`.
nix-darwin installs `/opt/homebrew/bin/agy` on switch. Homebrew manages updates; the cask disables automatic updates.

**About `herdr-plus`:** the plugin is declared in `home.nix` (`herdrPlugins`) and installed on home-manager activation when missing (`herdr plugin install cloudmanic/herdr-plus --yes`).
Authored plugin config (worktree auto-layout, quick-actions) lives under `home/.config/herdr/plugins/config/cloudmanic.herdr-plus/` and is symlinked into the home directory.
The socket, session, and installed package stay in `~/.local/herdr`, with `~/.config/herdr` pointing there. `rebuild.sh` pins that directory before it retargets `~/.dotfiles`, so the running server stays on the same socket.
To add another herdr plugin later, append its `owner/repo` to `herdrPlugins` and put config under `plugins/config/<owner>.<repo>/`.

**Heads-up:**

- `home/AGENTS.md` is my personal agent policy, and `home.nix` installs it for Claude, Codex, and opencode.
  If you clone this repo, you'd silently inherit my agent instructions - edit or delete `home/AGENTS.md` if you don't want that.
- The `cc` and `co` shell aliases in `home.nix` are high-agency shortcuts: `claude --dangerously-skip-permissions` and `codex --full-auto`.
  They're convenient for me, but know what they do before you use them.

## Repo tour

- `flake.nix` - the entry point.
  Wires up nixpkgs, nix-darwin, home-manager, and nix-homebrew, and declares the `mac` machine.
- `configuration.nix` - system-level config: macOS defaults, Homebrew.
- `home.nix` - user-level config: shell, packages, prompt, and the symlinks described below.
- `rebuild.sh` - re-applies the config after the first switch.
  Run this every time you make a change.
- `home/` - the actual config files that get symlinked into place; the sections below explain the shared symlink model and Pi's narrower selective setup.

## How the symlinks work

The files under `home/` are the real files - editing them here is editing your live config, no rebuild needed to see the change in your editor.
`home.nix` uses `mkOutOfStoreSymlink` to point paths like `~/.config/nvim` straight at `home/.config/nvim` in this repo, so the two never drift out of sync.
You only run `./rebuild.sh` when you change something that isn't just a symlinked file, like a package list or a system default.

## agent-desktop

`home.nix` `ensureAgentDesktop` installs [agent-desktop](https://agent-browser.dev/desktop) if it is missing, then its Claude Code skills if `~/.claude/skills/agent-desktop` is missing:

```sh
npm install -g --ignore-scripts agent-desktop
npx -y skills@1.7.4 add https://github.com/vercel-labs/agent-desktop \
  --skill agent-desktop --skill agent-desktop-macos -g -a claude-code -y
```

The package bundles its native binaries, so `--ignore-scripts` is safe; calls only go through a Node launcher. The installed skills do not update with the CLI. `agent-desktop skills get desktop` always prints the matching version.

Grant macOS Accessibility permission by hand: System Settings > Privacy & Security > Accessibility, then enable the terminal app that runs agent-desktop. Run `agent-desktop permissions` to check it.

## Pi configuration

This matches [Kun's Pi agent config](https://blog.kunchenguid.com/p/kuns-pi-agent-config): `settings.json`, `models.json`, `rose-pine-moon`, the terminal-title extension, and Calm.

`home.nix` `ensurePi` installs the official CLI if `pi` is missing. It prefers the native installer, then npm:

```sh
curl -fsSL https://pi.dev/install.sh | sh
# fallback:
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Activation puts asdf's Node (`~/.asdf/shims`) first so an npm-backed install does not land in Homebrew's Node prefix. Authenticate yourself inside Pi with `/login`.

[Pi Launcher](https://github.com/kunchenguid/homebrew-tap) is still optional and not declared here:

```sh
brew install --cask kunchenguid/tap/pi-launcher
```

Home Manager owns exactly two repository-authored Pi directories: `~/.pi/agent/themes` and `~/.pi/agent/extensions`. It also links `models.json`, `settings.json`, and `provider-failover.json` as individual files. The local extension directory is for public, repository-authored extensions only - third-party package code never belongs there. Run `/reload` after editing a local extension or other Pi resources. The terminal-title extension shows a spinner while Pi is working, then a completion mark with the session name or current directory. The `rose-pine-moon` theme was authored clean-room from the public [Rosé Pine Moon palette](https://rosepinetheme.com/palette) and Pi's [public theme schema](https://raw.githubusercontent.com/earendil-works/pi/main/packages/coding-agent/src/modes/interactive/theme/theme-schema.json), not from a private or live theme file.

### Pi Calm

`home/.pi/agent/extensions/calm` is a standalone local Pi extension. Home Manager's existing global extensions-directory link makes Pi auto-load it without another declaration. `/calm` toggles a conversation-only presentation mode and is off by default. Its choice is stored locally in `~/.pi/agent/calm` (or the directory selected by `PI_CODING_AGENT_DIR`), not in this repository or Home Manager. Adapted from Firstmate under the bundled MIT license, Calm imports no Firstmate modules and has no Firstmate runtime dependency.

When enabled, Calm hides collapsed thinking and the call/result shells for Pi's seven built-in tools (`read`, `bash`, `edit`, `write`, `grep`, `find`, and `ls`) without leaving blank transcript rows. During an active run it replaces Pi's working row with a two-line animated blue-water, yellow-boat widget. `/calm` restores Pi's stock rendering and preserves the existing Ctrl+O tool-expansion choice.

Calm never changes prompts, tool execution, model context, session data, or ordering. `/share` and `/export` use the complete stock transcript. Generic custom tools, images, and unsupported Pi transcript classes deliberately remain visible because Pi has no safe general-purpose transcript filter. If a future Pi release no longer exports the exact collapsed-thinking rendering seam, Calm logs one diagnostic and leaves only that adapter disabled; all other behavior remains available.

Pi's package system declares three third-party sources in the linked global `settings.json`:

- `npm:pi-web-access@0.14.0` - web search and page fetch, which stock Pi does not ship.
- `npm:@ryan_nookpi/pi-extension-codex-fast-mode@0.2.6` - the exact public npm release from `ryan_nookpi`.
- `git:github.com/algal/pi-openai-server-compaction@c6d593087709e9481223dc6c6c2269b371b5e055` - the exact public `algal` commit for experimental OpenAI server-side compaction.
- `npm:pi-multi-account` - provider failover across Anthropic, Codex, Kimi, and Cursor.

The version and commit are immutable pins, so Pi does not move them during package updates. Deliberate updates require a new source and security audit, followed by an explicit pin change in `home/.pi/agent/settings.json`. On Pi 0.82.0, global settings declarations install missing pinned packages automatically at startup. No one-time install command is required. Pi keeps the downloaded npm and git package trees in its own unmanaged `~/.pi/agent/npm` and `~/.pi/agent/git` runtime directories, outside Home Manager and Git tracking.

Both packages execute with your full user permissions and must be trusted like any other executable code. The compaction package is experimental, sends the relevant OpenAI compaction and continuity data to OpenAI, and upstream declares the stale peer range `>=0.80.9 <0.81.0`; this exact immutable ref was locally proven to load and perform remote compaction on Pi 0.82.0. Do not treat that proof as a guarantee for a different Pi version or a different package ref.

Home Manager deliberately does not manage `~/.pi/agent` itself, or Pi authentication, sessions, trust decisions, caches, npm/git package trees, or any other runtime state. The model overrides contain no credentials or endpoint settings, do not choose a default model, and only take effect after you authenticate Pi yourself. Package source code is not vendored into this repository.

## Notes

The first time you launch `nvim`, it bootstraps [lazy.nvim](https://github.com/folke/lazy.nvim) by cloning plugins from GitHub.
That needs network access once; after that it's offline.
Neovim and Ghostty both use the rose-pine moon theme.
Neovim keeps italics off and uses a transparent background on macOS, Windows, and WSL so it matches the terminal setup.

## License

This repo is licensed under MIT No Attribution.
See `LICENSE`.
