<!-- markdownlint-disable -->

# Hardening Report: nolabs-ai--runseal/v0.3.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **nolabs-ai--runseal/v0.3.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a), direct expression interpolation: the 'Setup Runseal' step puts an expression straight into its run: script: `run: bash "${{ github.action_path }}/setup.sh"`. Any ${{ }} inside a run: block is filled in before the shell parses the script. Fix: add `RUNSEAL_ACTION_PATH: ${{ github.action_path }}` to the step's env block (it is already there) and use `run: bash "$RUNSEAL_ACTION_PATH/setup.sh"`. Alternatively use `"$GITHUB_ACTION_PATH/setup.sh"`.

Locations:

- `action.yml:50`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d917dcc..337dcb6 100644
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
@@ -67,7 +84,7 @@ runs:
         RUNSEAL_AUDIT_DIR: ${{ runner.temp }}/runseal-audit
     - name: Upload Runseal audit
       if: ${{ always() && (inputs.audit == 'artifact' || inputs.audit == 'true') }}
       uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7.0.1
       with:
         name: runseal-audit
         path: ${{ runner.temp }}/runseal-audit

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

The 'Setup Runseal' step in action.yml no longer puts `${{ github.action_path }}` straight into its run: script. It now runs `bash "$RUNSEAL_ACTION_PATH/setup.sh"`, using the RUNSEAL_ACTION_PATH variable the step's env block already set. This is the same change the previous harden made, so the prior-fix finding is covered too. The step uses bash, so the plain `$VAR` form is right. Nothing in the action uses the action's own ref or repository name, or searches the runner's _actions directory, so no other changes were needed. I haven't run the action to test the change.

