# lint-staged-repro

Repro for local package binaries not found via project-level configuration

## Steps to Reproduce

No install/setup required

### (1) Stage a change in one or more project folders

```bash
touch projects/a/test
touch projects/b/test
touch projects/c/test
git add -A
```

### (2) From repo root, run `lint-staged` with version 16.2.7

```bash
npx lint-staged@16.2.7
```

### (3) Observe command succeeds

> Run with `--verbose` flag for confirmation that staged files are sent to per-project commands

Example running version 16.2.7 (with `--verbose`):

```text
✔ Backed up original state in git stash (5317416)
✔ Running tasks for staged files...
✔ Applying modifications from tasks...
✔ Cleaning up temporary files...

→ example-command:
example-command from (a) /path/to/repo/projects/a/test

→ example-command:
example-command from (b) /path/to/repo/projects/b/test

→ example-command:
example-command from (c) /path/to/repo/projects/c/test
```

### (4) From repo root, run `lint-staged` with version >=16.3.0 (tested up to 17.3.0)

```bash
npx lint-staged@16.3.0
npx lint-staged@^16
npx lint-staged@17.3.0
```

### (5) Observe command fails with `ENOENT`

Example running version 16.3.0:

```text
✔ Backed up original state in git stash (20d737e)
⚠ Running tasks for staged files...
  ❯ projects/a/package.json — 1 file
    ❯ * — 1 file
      ✖ example-command [ENOENT]
  ❯ projects/b/.lintstagedrc — 1 file
    ❯ * — 1 file
      ✖ example-command [ENOENT]
  ❯ projects/c/.lintstagedrc.js — 1 file
    ❯ * — 1 file
      ✖ example-command [ENOENT]
↓ Skipped because of errors from tasks.
✔ Reverting to original state because of errors...
✔ Cleaning up temporary files...

✖ Task failed to spawn: example-command
ENOENT

✖ Task failed to spawn: example-command
ENOENT

✖ Task failed to spawn: example-command
ENOENT
```

Example running version 17.3.0:

```text
⋯ Backing up original state…
✔ Done backing up original state (b4787a1)!
⋯ Running tasks for staged files…
    projects/a/package.json — 1 file
      * — 1 file
        ⋯ example-command
    projects/b/.lintstagedrc — 1 file
      * — 1 file
        ⋯ example-command
    projects/c/.lintstagedrc.js — 1 file
      * — 1 file
        ⋯ example-command

✖ example-command
✖ example-command
✖ example-command

✖ Failed to run tasks for staged files!
↓ Skipped staging changes from tasks…
⋯ Reverting to original state because of errors…
✔ Done reverting to original state!
⋯ Cleaning up temporary files…
✔ Done cleaning up temporary files!

✖ Task failed to spawn: example-command
ENOENT

✖ Task failed to spawn: example-command
ENOENT

✖ Task failed to spawn: example-command
ENOENT
```

### (6) Extra: Simulate a root-level binary clobbering project-level

Add a root-level example-command and repeat steps 2-5:

```bash
mkdir -p node_modules/.bin
cat > node_modules/.bin/example-command<< 'EOF'
#!/usr/bin/env bash
echo "example-command from (root) $*"
EOF
chmod+x node_modules/.bin/example-command
```

Observe that all commands now succeed.
However, `--verbose` reveals that versions >=16.3.0 find the root-level example-command:

```text
→ example-command:
example-command from (root) /path/to/repo/projects/a/test
```
