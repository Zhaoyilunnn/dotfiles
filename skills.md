# Personal skills

This is the source list for third-party skills I use globally. The skill files are installed by their own tools; chezmoi does not copy them into the home directory.

## Archify

- Source: https://github.com/tt-a1i/archify
- Skill: `archify`
- Purpose: Create interactive architecture, workflow, sequence, data-flow, and lifecycle diagrams.
- Install for Codex:

  ```bash
  npx skills add tt-a1i/archify --skill archify --agent codex --global --yes
  ```

- Update CLI-managed skills: `npx skills update --global`

After installing, use `npx skills ls -g` to confirm that Archify is tracked by the CLI.

## I Have ADHD

- Source: https://github.com/ayghri/i-have-adhd
- Skill: `i-have-adhd`
- Purpose: Make coding agent responses easier to scan by leading with the answer and keeping supporting details brief.
- Install for Codex:

  ```bash
  npx skills add ayghri/i-have-adhd --skill i-have-adhd --agent codex --global --yes
  ```

## Greptile skills

- Source: https://github.com/greptileai/skills
- Skills: `check-pr`, `cli-review`, `greploop`
- Purpose: Check PR review comments and status, run local Greptile reviews, and repeat review and fixes.
- Install for Codex:

  ```bash
  npx skills add greptileai/skills --skill check-pr --agent codex --global --yes
  npx skills add greptileai/skills --skill cli-review --agent codex --global --yes
  npx skills add greptileai/skills --skill greploop --agent codex --global --yes
  ```
