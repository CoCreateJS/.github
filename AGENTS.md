# CoCreateJS polyrepo workflow

CoCreateJS is a parent Git repository containing independent module repositories as submodules. Each module keeps its own history, Conventional Commit and semantic versioning behavior, build, and release lifecycle.

## Coordinated commits

- Start coordinated status, commit, and push work from the CoCreateJS root.
- Inspect root-owned changes with `git status --short --branch`. Inspect file-level child changes with `git submodule foreach --recursive 'git status --short --branch'`; root status reports changed submodule references but not the files changed inside each child. CoC status is optional and may be used for its configured multi-repository view.
- Confirm the relevant paths, branch, upstream, staged and unstaged diffs, and untracked files before committing. Include only repositories and changes relevant to the current task.
- In every affected module, stage only relevant paths and create a repository-specific Conventional Commit. Preserve the module's existing branch, merge, build, test, and release conventions. Keep commit types meaningful (`feat`, `fix`, `perf`, `refactor`, `docs`, `test`, or `chore`) and use the repository's established breaking-change format when needed.
- After module commits, stage their updated gitlinks in CoCreateJS along with any relevant root-owned files. Create one descriptive parent commit representing the coordinated change, such as `feat(cluster): dynamic TCP configuration`. For changes spanning modules, use a clear parent scope and summary.
- Push affected module branches before pushing CoCreateJS. Use `git push --recurse-submodules=on-demand` when it fits the configured remotes, then verify the affected child branches, pushed gitlinks, root branch/upstream, and final clean status. Never force-push as part of this routine.
- If only root-owned files change, commit and push the root without creating empty child commits. Do not treat this workflow as authorization to commit unrelated work.

Follow each repository's local instructions and established release workflow. Do not run tests unless requested.
