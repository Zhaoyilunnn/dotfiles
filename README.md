# dotfiles

Chezmoi manages Neovim (`~/.config/nvim`, exact) and global Codex instructions
(`~/.codex/AGENTS.md`). [Buddy](https://github.com/Zhaoyilunnn/guarded-buddy)
manages shared skills separately.

```sh
# With Buddy installed and the shared folder available
buddy init --path "$HOME/Cloud/buddy"
chezmoi init --apply Zhaoyilunnn
```

Buddy is optional. The template reads `sync.path` from the local Buddy config
and the research library path from `PAPERLIB_HOME`. To override either, set
machine-specific values with `chezmoi edit-config`.

```toml
[data]
sessionHistoryDir = "/path/to/buddy-history"
paperlibHome = "/path/to/library"
```

After changing local paths, run `chezmoi diff` and `chezmoi apply`.
Start a new Codex session to load the updated instructions.
