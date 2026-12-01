<!-- markdownlint-disable -->

# Hardening Report: nolabs-ai--runseal/v0.3.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **nolabs-ai--runseal/v0.3.4** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed straight into run: blocks in composite action.yml. Step 'Setup Runseal' has `run: bash "${{ github.action_path }}/setup.sh"` and step 'Run sealed command' has `run: bash "${{ github.action_path }}/scripts/run-sealed.sh"`. Use the runner-provided "$GITHUB_ACTION_PATH" env var instead (for example `bash "$GITHUB_ACTION_PATH/setup.sh"`).

Locations:

- `action.yml:54`
- `action.yml:63`

### github-env-injection (severity: high)

setup.sh is the supporting script run by the 'Setup Runseal' step. It writes `echo "${install_dir}" >> "${GITHUB_PATH}"` in three places without first running `printf '%s' ... | tr -d '\n\r'`. install_dir is built from workflow-controlled data: RUNNER_TOOL_CACHE (inherited env), the version from inputs.runseal-version / inputs.nono-version (passed through strip_v), and RUNSEAL_ACTION_PATH. A value containing a newline could add extra PATH entries. Strip newlines and carriage returns from install_dir before each write.

Locations:

- `setup.sh:160`
- `setup.sh:180`
- `setup.sh:201`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index de58c82..b22c40f 100644
--- a/action.yml
+++ b/action.yml
@@ -49,9 +49,26 @@ inputs:
 runs:
   using: "composite"
   steps:
     - name: Setup Runseal
       shell: bash
-      run: bash "${{ github.action_path }}/setup.sh"
+      run: bash "$GITHUB_ACTION_PATH/setup.sh"
       env:
         RUNSEAL_VERSION: ${{ inputs.runseal-version }}
         NONO_VERSION: ${{ inputs.nono-version }}
@@ -60,7 +77,7 @@ runs:
         GH_TOKEN: ${{ github.token }}
     - name: Run sealed command
       shell: bash
-      run: bash "${{ github.action_path }}/scripts/run-sealed.sh"
+      run: bash "$GITHUB_ACTION_PATH/scripts/run-sealed.sh"
       env:
         RUNSEAL_RUN: ${{ inputs.run }}
         RUNSEAL_POLICY: ${{ inputs.policy }}
@@ -72,7 +89,7 @@ runs:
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

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed setup.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup.sh b/setup.sh
index 1f8667b..d09a185 100644
--- a/setup.sh
+++ b/setup.sh
@@ -27,6 +27,13 @@ detect_target() {
     esac
 }
 
+append_github_path() {
+    local dir="$1"
+    local safe
+    safe="$(printf '%s' "${dir}" | tr -d '\n\r')"
+    echo "${safe}" >> "${GITHUB_PATH}"
+}
+
 strip_v() {
     local version="$1"
     printf '%s' "${version#v}"
@@ -183,7 +190,7 @@ install_release_binary() {
     if [[ -x "${install_dir}/${name}" ]]; then
         echo "${name} v${version} already installed at ${install_dir}/${name}"
         verify_cached_binary "${name}" "${repo}" "${version}" "${target}" "${install_dir}" "${asset}"
-        echo "${install_dir}" >> "${GITHUB_PATH}"
+        append_github_path "${install_dir}"
         export PATH="${install_dir}:${PATH}"
         return
     fi
@@ -204,7 +211,7 @@ install_release_binary() {
         rm -f "${asset}" "${sums_asset}"
     )
     chmod +x "${install_dir}/${name}"
-    echo "${install_dir}" >> "${GITHUB_PATH}"
+    append_github_path "${install_dir}"
     export PATH="${install_dir}:${PATH}"
 }
 
@@ -225,7 +232,7 @@ install_runseal_from_source() {
         cp target/release/runseal "${install_dir}/runseal"
     )
     chmod +x "${install_dir}/runseal"
-    echo "${install_dir}" >> "${GITHUB_PATH}"
+    append_github_path "${install_dir}"
     export PATH="${install_dir}:${PATH}"
 }
 

```

Locations:

- `setup.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

I fixed all four findings by re-applying the previous harden's changes. In action.yml, both run: steps now call "$GITHUB_ACTION_PATH/setup.sh" and "$GITHUB_ACTION_PATH/scripts/run-sealed.sh" instead of putting the github.action_path expression directly in the shell command. In setup.sh, I added an append_github_path helper that removes newline and carriage-return characters from the directory before writing it to $GITHUB_PATH, and I swapped it in for all three direct writes. The cleaned value is saved to a variable and written on a separate line, so errexit and pipefail still behave as before. Nothing was run to test these changes.

