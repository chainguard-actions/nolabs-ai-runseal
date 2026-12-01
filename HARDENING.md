<!-- markdownlint-disable -->

# Hardening Report: nolabs-ai--runseal/v0.3.2

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **nolabs-ai--runseal/v0.3.2** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Setup Runseal' step puts a GitHub Actions expression straight into a run: script: `run: bash "${{ github.action_path }}/setup.sh"`. The value is substituted into the script text before the shell parses it. The step already sets RUNSEAL_ACTION_PATH from github.action_path in its env block, so the line should be `bash "$GITHUB_ACTION_PATH/setup.sh"` or `bash "$RUNSEAL_ACTION_PATH/setup.sh"`.

Locations:

- `action.yml:50`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d917dcc..25073dd 100644
--- a/action.yml
+++ b/action.yml
@@ -45,9 +45,26 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Setup Runseal
       shell: bash
-      run: bash "${{ github.action_path }}/setup.sh"
+      run: bash "$RUNSEAL_ACTION_PATH/setup.sh"
       env:
         RUNSEAL_VERSION: ${{ inputs.runseal-version }}
         NONO_VERSION: ${{ inputs.nono-version }}

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

In action.yml, the 'Setup Runseal' step had `bash "${{ github.action_path }}/setup.sh"` inline in its run: script. I changed it to `bash "$RUNSEAL_ACTION_PATH/setup.sh"`, using the variable the step's env: block already sets from github.action_path. This is the same change the previous harden made. The step runs under bash, so the $VAR form is correct there. No other files were changed and nothing was tested.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

setup.sh has a new add_to_github_path helper. It removes newlines and carriage returns with printf '%s' | tr -d '\n\r' before appending a directory to $GITHUB_PATH. All three places that wrote install_dir to $GITHUB_PATH now go through it: the cached-binary branch and the fresh-download branch of install_release_binary, and install_runseal_from_source. I re-read the cached-binary call site to confirm the replacement landed there; the other two I confirmed by search only. I didn't run the script. The helper takes its value as an argument and doesn't nest a command substitution, so a failure under set -e still stops the script. Nothing else changed: action.yml already passes its inputs through env:, so it didn't need editing.

