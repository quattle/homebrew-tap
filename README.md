# quattle Homebrew tap

    brew install quattle/tap/quattle

Installs the quattle command line: `quattle ls`, `quattle put`, `quattle sync`, `quattle serve`, `quattle mcp`, and the rest, plus `git-annex-remote-quattle`. It runs on Homebrew's Python, with nothing else to install.

Sign in once with a read token and a write token from the Automation tab in Active Links:

    quattle login

On a Mac, they're kept in your Keychain. You can set `QUATTLE_READ_TOKEN` and `QUATTLE_WRITE_TOKEN` instead.

Upgrade with `brew upgrade quattle`. Docs: https://quattle.app/docs
