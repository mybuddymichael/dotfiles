# Set up a new Mac

`mise bootstrap` sets up the Mac from [`mise/config.toml`](mise/config.toml). It installs the tools, Homebrew packages, App Store apps, and casks, links the dotfiles, and applies the macOS settings and login shell.

It needs mise 2026.12.15 or later. Older versions fail to build some Homebrew packages from source.

## Before you start

1. Sign in to iCloud and the App Store. If you skip this, mise opens a sign-in window for each App Store app and then stops before it links the dotfiles.
2. Install Homebrew. Its installer also installs the Xcode Command Line Tools.
   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   eval "$(/opt/homebrew/bin/brew shellenv)"
   ```
3. Install `mas`, which mise uses to install App Store apps.
   ```bash
   brew install mas
   ```
4. Install mise.
   ```bash
   curl -fsSL https://mise.run | sh
   export PATH="$HOME/.local/bin:$PATH"
   ```

## Run it

```bash
mise bootstrap --from https://github.com/mybuddymichael/dotfiles --from-dir ~/dotfiles --config-dir mise
```

This clones the repo to `~/dotfiles` and links `~/.config/mise` to `~/dotfiles/mise`. If a step fails, fix it and run the command again. Finished steps are skipped or safe to repeat.

If mise stops because a file already exists where a dotfile link belongs, move that file away and run the command again.

## Afterwards

1. Open a new terminal, so fish and the new tools load.
2. Sign in to 1Password and turn on its SSH agent under Settings > Developer. Add the agent to `~/.ssh/config`:
   ```
   Host *
     IdentityAgent "~/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"
   ```
3. Switch the repo to SSH and set up `jj`.
   ```bash
   cd ~/dotfiles
   git remote set-url origin git@github.com:mybuddymichael/dotfiles.git
   ssh -T git@github.com
   jj git init --colocate
   ```
4. Install these by hand: Xcode, Elyx, Factorio, SF Symbols beta, and Supercut.

Commits are signed through 1Password with the key in `git/config` and `jj/config.toml`. To use a different key on one Mac, set `user.signingkey` in `~/.gitconfig` and `signing.key` in `~/.jjconfig.toml`. Neither file is in this repo.

## Later changes

Add tools, packages, App Store apps, dotfile links, and macOS settings to `mise/config.toml`. Add casks to `Brewfile.cask`. Then preview and apply:

```bash
mise bootstrap --dry-run
mise bootstrap
```

To use changes pushed from another Mac, commit your own changes first, then pull and apply:

```bash
cd ~/dotfiles
jj git fetch
jj new master
mise bootstrap
```

## Keep everything updated

See what's outdated, then update it:

```bash
mise outdated; brew outdated; mas outdated
mise run update
```

This updates mise, the tools, everything Homebrew installed, and the App Store apps in `mise/config.toml`. Save your work first, because Homebrew quits some apps to update them. It can also move an app to a new major version, so check `brew outdated` for apps with paid upgrades. Some installers ask for your password. If a step fails, fix it and run the command again.

Restart Rift afterwards if it was updated. Update Xcode and the apps you installed by hand yourself.

## Color profiles

Color profiles in `~/Documents/color profiles` are copied to `~/Library/ColorSync/Profiles`. Existing profiles are never overwritten.
