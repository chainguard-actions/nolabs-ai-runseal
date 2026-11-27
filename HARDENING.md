<!-- markdownlint-disable -->

# Hardening Report: nolabs-ai--runseal/v0.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **nolabs-ai--runseal/v0.3.0** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a) violation: the 'Setup Runseal' step puts a GitHub Actions expression straight into the run: script: `run: bash "${{ github.action_path }}/setup.sh"`. The expression is substituted into the script before the shell runs. Use the env var that is already set instead: `run: bash "$RUNSEAL_ACTION_PATH/setup.sh"` (or "$GITHUB_ACTION_PATH/setup.sh").

Locations:

- `action.yml:49`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the 'Setup Runseal' step's run: line had a ${{ github.action_path }} expression pasted straight into the shell script. It now reads bash "$RUNSEAL_ACTION_PATH/setup.sh" instead. The step's env: block already set RUNSEAL_ACTION_PATH to github.action_path and the step uses shell: bash, so this is a plain bash variable and needs nothing else. I also searched the action for uses of github.action_ref or github.action_repository that would point at the mirror instead of upstream, and found none. Nothing was run or tested.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

setup.sh: I added an add_to_github_path helper. It removes CR and LF from the path before writing it to $GITHUB_PATH, and it now replaces all three direct `echo "${install_dir}" >> "${GITHUB_PATH}"` writes (two in the release install, one in the source install). resolve_version now also stops with an error if the requested version contains a CR or LF. It runs inside a command substitution, so under set -e this ends the script. Normal values like latest, 1.2.3 and v1.2.3 are handled as before. I didn't change action.yml: its inputs already go through env vars. I haven't run the script after these changes.

