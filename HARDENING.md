<!-- markdownlint-disable -->

# Hardening Report: nolabs-ai--runseal/v0.3.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **nolabs-ai--runseal/v0.3.2** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Sub-rule (a): the 'Setup Runseal' step puts a GitHub Actions expression straight into the run: script: `run: bash "${{ github.action_path }}/setup.sh"`. The value is substituted into the script text before the shell parses it. Fix: use the RUNSEAL_ACTION_PATH env var the step already sets, or the runner-provided GITHUB_ACTION_PATH, and quote it, e.g. `run: bash "$RUNSEAL_ACTION_PATH/setup.sh"`.

Locations:

- `action.yml:50`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

In action.yml, the 'Setup Runseal' step no longer puts the action path expression straight into its run: script. It now runs bash "$RUNSEAL_ACTION_PATH/setup.sh", using the env var the step already sets to the same value (github.action_path). The value is quoted, so it is passed as one argument. The step runs under shell: bash, so the $VAR syntax is correct. No other changes.

