<!-- markdownlint-disable -->

# Hardening Report: noise-rest--tf-via-pr/v13.7.11

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **noise-rest--tf-via-pr/v13.7.11** was hardened automatically. 3 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'setup' writes values from workflow-controlled sources to special environment files without the `printf '%s' ... | tr -d '\n\r'` step. (1) The `{ ... } >> "$GITHUB_ENV"` block writes `GH_REPO=$GH_REPO`, `GH_TOKEN=$GH_TOKEN` (inputs.token), `TF_CLI_ARGS=${TF_CLI_ARGS:+...}` (inherited process env) and `TF_WORKSPACE=$INPUTS_ARG_WORKSPACE` (env.TF_WORKSPACE || inputs.arg-workspace) as plain lines. A newline in any of these values adds new environment variables, such as LD_PRELOAD or NODE_OPTIONS. (2) The `output()` helper writes values built from inputs.arg-* (fmt/init/validate/plan/parity/apply/all) to $GITHUB_OUTPUT between a FIXED heredoc delimiter `EOARGTFVIAPR`, so a value containing that line can add more outputs. (3) `echo "chdir=$(args chdir)"`, `echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan"`, `echo "pr=$pr_number"` (from inputs.pr-number), and `GH_IDENTIFIER_NAME=$name` / `name=$name` (from inputs.tool) are written without stripping newlines.

Locations:

- `action.yml:82`
- `action.yml:100`
- `action.yml:109`
- `action.yml:117`
- `action.yml:142`
- `action.yml:147`

### github-env-injection (severity: high)

Step 'post' writes multi-line values to $GITHUB_OUTPUT between FIXED heredoc delimiters: `result<<EORESULTTFVIAPR` (TF console output), `diff<<EODIFFTFVIAPR` (TF diff), and `comment_body<<EOCOMMENTTFVIAPR`. The comment body includes inputs.comment-pos-1..6, the triggering actor, the console output and the command. A value containing the delimiter line ends the block early, and every line after it becomes a new output. It also writes `summary=$summary` (taken from console output) and `run_url=...$GH_REPO...` without `printf '%s' | tr -d '\n\r'`. The `command` value only has '\n' stripped, not '\r'.

Locations:

- `action.yml:373`
- `action.yml:378`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 476a647..d11dc1f 100644
--- a/action.yml
+++ b/action.yml
@@ -6,6 +6,23 @@ description: Plan and apply Terraform/OpenTofu via PR automation, using best pra
 runs:
   using: composite
   steps:
     - id: setup
       env:
         GH_COMMIT_SHA: ${{ github.event.pull_request.head.sha || github.event.workflow_run.head_sha || github.sha }}
@@ -69,16 +86,17 @@ runs:
         GH_API="X-GitHub-Api-Version:2022-11-28"
         GH_PER_PAGE="per_page=100"
         export GH_HOST="${GITHUB_SERVER_URL#*://}"
+        sanitize() { printf '%s' "$1" | tr -d '\n\r'; }
         {
           echo "GH_API=$GH_API"
-          echo "GH_HOST=$GH_HOST"
+          echo "GH_HOST=$(sanitize "$GH_HOST")"
           echo "GH_PER_PAGE=$GH_PER_PAGE"
-          echo "GH_REPO=$GH_REPO"
-          echo "GH_TOKEN=$GH_TOKEN"
-          echo "TF_CLI_ARGS=${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color"
+          echo "GH_REPO=$(sanitize "$GH_REPO")"
+          echo "GH_TOKEN=$(sanitize "$GH_TOKEN")"
+          echo "TF_CLI_ARGS=$(sanitize "${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color")"
           echo "TF_IN_AUTOMATION=true"
           echo "TF_INPUT=false"
-          echo "TF_WORKSPACE=$INPUTS_ARG_WORKSPACE"
+          echo "TF_WORKSPACE=$(sanitize "$INPUTS_ARG_WORKSPACE")"
         } >> "$GITHUB_ENV"
 
         # CLI arguments, one per line, keyed by name.
@@ -97,7 +115,11 @@ runs:
           for value in "${values[@]}"; do arg[$name]+="-$name=$value"$'\n'; done
         done
         args() { for name; do printf '%s' "${arg[$name]}"; done; }
-        output() { printf '%s<<EOARGTFVIAPR\n%s\nEOARGTFVIAPR\n' "$1" "$2" >> "$GITHUB_OUTPUT"; }
+        output() {
+          local eof
+          eof="EOARGTFVIAPR_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"
+          printf '%s<<%s\n%s\n%s\n' "$1" "$eof" "$2" "$eof" >> "$GITHUB_OUTPUT"
+        }
 
         # OpenTofu supports variables during init and validate.
         tofu_vars=()
@@ -106,7 +128,8 @@ runs:
         apply_vars=()
         if [[ -n "${arg[auto-approve]}" ]]; then apply_vars=(var-file var); fi
 
-        echo "chdir=$(args chdir)" >> "$GITHUB_OUTPUT"
+        chdir_arg="$(args chdir)"
+        echo "chdir=$(sanitize "$chdir_arg")" >> "$GITHUB_OUTPUT"
         output fmt "$(args check diff list recursive write)"
         output init "$(args backend-config backend "${tofu_vars[@]}" force-copy from-module get lock-timeout lock lockfile migrate-state plugin-dir reconfigure test-directory upgrade)"
         output validate "$(args "${tofu_vars[@]}" no-tests test-directory)"
@@ -114,7 +137,7 @@ runs:
         output parity "$(args destroy var-file var compact-warnings concise generate-config-out lock-timeout lock parallelism refresh-only refresh replace target)"
         output apply "$(args destroy "${apply_vars[@]}" backup compact-warnings concise lock-timeout lock parallelism refresh-only refresh replace state-out state target auto-approve)"
         output all "$(args workspace backend-config backend backup check compact-warnings concise destroy detailed-exitcode diff force-copy from-module generate-config-out get list lock-timeout lock lockfile migrate-state no-tests parallelism plugin-dir reconfigure recursive refresh-only refresh replace state-out state target test-directory upgrade var-file var write auto-approve)"
-        echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan" >> "$GITHUB_OUTPUT"
+        echo "path=$(sanitize "${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan")" >> "$GITHUB_OUTPUT"
 
         # Get PR number for different event triggers.
         if [[ -n "$INPUTS_PR_NUMBER" ]]; then
@@ -139,11 +162,13 @@ runs:
           esac
         fi
         pr_number="${pr_number:-0}"
+        pr_number="$(sanitize "$pr_number")"
         echo "pr=$pr_number" >> "$GITHUB_OUTPUT"
 
         # Identify the workflow run by MD5 hash of its distinguishing arguments.
         hash=$(args chdir workspace backend-config var-file var replace target destroy | sed 's/^/ /' | tr -d '\n' | md5sum)
         name="${INPUTS_TOOL}-${pr_number}-${hash%% *}.tfplan"

... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

All changes are in action.yml. I haven't run the action to test them.

Setup step: I added a sanitize() helper (printf '%s' | tr -d '\n\r'). Every value it writes to GITHUB_ENV or GITHUB_OUTPUT now goes through it except the fixed literals (GH_API, GH_PER_PAGE, TF_IN_AUTOMATION, TF_INPUT) and the multi-line outputs handled below. That covers GH_HOST, GH_REPO, GH_TOKEN, TF_CLI_ARGS, TF_WORKSPACE, chdir, path, pr, GH_IDENTIFIER_NAME and name. Command output is saved to a variable first and cleaned afterwards, so a failing command still stops the step. The output() helper writes the argument lists, which span several lines. It now uses a delimiter drawn from /dev/urandom on every call instead of the fixed EOARGTFVIAPR, so the lines are kept as they are.

Post step: 'result', 'diff' and 'comment_body' also get random /dev/urandom delimiters in place of the fixed EORESULTTFVIAPR, EODIFFTFVIAPR and EOCOMMENTTFVIAPR. Their contents are unchanged. 'command' now has \r removed as well as \n, and 'summary' and 'run_url' are now cleaned too.

This puts back the previous harden's changes (the prior-fix finding) and adds the delimiter and post-step fixes from the new findings.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the 'post' step of action.yml, the job and check_id writes to $GITHUB_OUTPUT now pass GH_CHECK_RUN_ID through the step's existing sanitize() helper.

