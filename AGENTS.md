# Working on Humanoid OS

- Keep history quasi-linear. Branch from the latest unmerged topic branch,
  or from `master` if there is none. Never commit directly to `master`.
- Merge branches into `master` in order, oldest first. Always create a merge
  commit (`git merge --no-ff`). Never fast-forward.
- Write code, documentation and commit messages in English.
- Keep changes small and easy to review. Use clear names and the simplest
  implementation that solves the task.
- Document only what works today. Leave out placeholders and promises of
  future features.
- Use the README for a brief project overview and first steps. Keep working
  notes and per-issue sections out of it. Put task-specific guides in `docs/`.

## Ansible

- Prefer small playbooks that each perform one clearly defined operation.
- Avoid premature abstractions. Introduce roles, shared tasks and variables
  only when a concrete need arises.
- Assume readers know Ansible. Show the `ansible-playbook` command directly.
  Use Pixi for the environment and linting. Do not wrap playbooks in Pixi tasks.

## Tests

- Add a test only when you can identify a concrete failure it would catch in
  this repository. A change may need no new tests.
- Do not retest behavior already provided by Ansible modules, libraries or
  other tools. Never add tests solely to increase coverage.
