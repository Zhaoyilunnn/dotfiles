# dotfiles

Chezmoi manages Neovim (`~/.config/nvim`, exact), global Codex instructions
(`~/.codex/AGENTS.md`), Codex memory settings and optional WSL service proxies.
The Codex configuration modifier requires Python 3.11 or later. It enables
local memories, generation and recall while preserving machine-specific settings.
Memory files stay on each machine.
[Buddy](https://github.com/Zhaoyilunnn/guarded-buddy) manages shared skills.
Keep its optional profile `AGENTS.md` unset so only chezmoi writes the Codex file.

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
# Optional on WSL. Use the address reachable from this distribution.
wslProxy = "http://127.0.0.1:10808"
```

After changing local paths, run `chezmoi diff` and `chezmoi apply`.
Start a new Codex session to load the updated instructions.

On WSL, setting `wslProxy` adds a `90-proxy.conf` drop-in under
`~/.config/systemd/user/` for `antigravity-cli-daemon.service` and
`lark-channel-bridge.bot.codex.service`. Use an HTTP proxy without credentials.
Both services bypass the proxy for loopback addresses. The Lark bridge also
bypasses it for `.feishu.cn`. The service units remain local.

When the drop-ins change, run `systemctl --user daemon-reload` and restart
the affected services when convenient. Unsetting `wslProxy` leaves existing
files in place. Remove those two drop-ins explicitly to disable the proxy.

## Shared skills

Install third-party skills once with Skills CLI in `~/.agents/skills`.
Use Buddy snapshots for custom skills. Review global sources with
`buddy import --npx`. Preview changes with `buddy sync --dry-run`, then run
`buddy sync` on each device. Use `buddy sync --skills` to skip history.

Run `buddy doctor` and `buddy init --check` after migrations. If an older
Codex installation left a separate copy in `~/.codex/skills`, compare both
directories and back up any local edits outside the skill roots. Links to
the same directory are safe to keep.
