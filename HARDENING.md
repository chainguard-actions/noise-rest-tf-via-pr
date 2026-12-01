<!-- markdownlint-disable -->

# Hardening Report: noise-rest--tf-via-pr/v13.7.9

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **noise-rest--tf-via-pr/v13.7.9** was hardened automatically. 3 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'setup' (composite action) writes workflow-controlled values to $GITHUB_ENV without the `printf '%s' ... | tr -d '\n\r'` step: `echo "GH_REPO=$GH_REPO"`, `echo "GH_TOKEN=$GH_TOKEN"` (from inputs.token), `echo "TF_CLI_ARGS=${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color"` (env var inherited from the caller) and `echo "TF_WORKSPACE=$INPUTS_ARG_WORKSPACE"` (from env.TF_WORKSPACE or inputs.arg-workspace), all grouped with `} >> "$GITHUB_ENV"`. `echo "GH_IDENTIFIER_NAME=$name" >> "$GITHUB_ENV"` also contains inputs.tool. It writes input-derived values to $GITHUB_OUTPUT without sanitization too: `echo "chdir=$(args chdir)"`, `echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan"`, `echo "pr=$pr_number"` (from inputs.pr-number) and `echo "name=$name"`. The `output()` helper writes multi-line input-derived CLI args between a fixed heredoc delimiter, `printf '%s<<EOARGTFVIAPR\n%s\nEOARGTFVIAPR\n'`. A value containing a newline or the line 'EOARGTFVIAPR' can add arbitrary env vars (e.g. LD_PRELOAD, BASH_ENV) or outputs.

Locations:

- `action.yml:80`
- `action.yml:98`

### github-env-injection (severity: high)

Step 'post' writes multi-line values to $GITHUB_OUTPUT between fixed heredoc delimiters: `echo "result<<EORESULTTFVIAPR"..."$console"...EORESULTTFVIAPR >> "$GITHUB_OUTPUT"`, `echo "diff<<EODIFFTFVIAPR"..."$diff_truncated"...` and `echo "comment_body<<EOCOMMENTTFVIAPR"..."$body"...`. $console and $diff come from TF output, which reflects attacker-influenced code and inputs. $body includes inputs.comment-pos-1..6, inputs-derived args and TF output. A line equal to the delimiter ends the block early and injects extra outputs. Single-line writes also skip the full sanitization: `echo "command=$command"` strips only '\n' (not '\r'), and `echo "summary=$summary"` (parsed from TF console output) and `echo "run_url=$run_url"` are written with no `tr -d '\n\r'`. The delimiters should be random values from /dev/urandom or openssl rand, and single-line values should go through `printf '%s' | tr -d '\n\r'`.

Locations:

- `action.yml:300`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 1ffa48b..4d4523b 100644
--- a/action.yml
+++ b/action.yml
@@ -6,6 +6,23 @@ description: Plan and apply Terraform/OpenTofu via PR automation, using best pra
 runs:
   using: composite
   steps:
     - id: setup
       env:
         GH_COMMIT_SHA: ${{ github.event.pull_request.head.sha || github.event.workflow_run.head_sha || github.sha }}
@@ -68,15 +85,16 @@ runs:
         # Environment variables.
         GH_API="X-GitHub-Api-Version:2022-11-28"
         export GH_HOST="${GITHUB_SERVER_URL#*://}"
+        sanitize() { printf '%s' "$1" | tr -d '\n\r'; }
         {
           echo "GH_API=$GH_API"
-          echo "GH_HOST=$GH_HOST"
-          echo "GH_REPO=$GH_REPO"
-          echo "GH_TOKEN=$GH_TOKEN"
-          echo "TF_CLI_ARGS=${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color"
+          echo "GH_HOST=$(sanitize "$GH_HOST")"
+          echo "GH_REPO=$(sanitize "$GH_REPO")"
+          echo "GH_TOKEN=$(sanitize "$GH_TOKEN")"
+          echo "TF_CLI_ARGS=$(sanitize "${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color")"
           echo "TF_IN_AUTOMATION=true"
           echo "TF_INPUT=false"
-          echo "TF_WORKSPACE=$INPUTS_ARG_WORKSPACE"
+          echo "TF_WORKSPACE=$(sanitize "$INPUTS_ARG_WORKSPACE")"
         } >> "$GITHUB_ENV"
 
         # CLI arguments, one per line, keyed by name.
@@ -95,7 +113,11 @@ runs:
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
@@ -104,7 +126,8 @@ runs:
         apply_vars=()
         if [[ -n "${arg[auto-approve]}" ]]; then apply_vars=(var-file var); fi
 
-        echo "chdir=$(args chdir)" >> "$GITHUB_OUTPUT"
+        chdir_arg="$(args chdir)"
+        echo "chdir=$(sanitize "$chdir_arg")" >> "$GITHUB_OUTPUT"
         output fmt "$(args check diff list recursive write)"
         output init "$(args backend-config backend "${tofu_vars[@]}" force-copy from-module get lock-timeout lock lockfile migrate-state plugin-dir reconfigure test-directory upgrade)"
         output validate "$(args "${tofu_vars[@]}" no-tests test-directory)"
@@ -112,7 +135,7 @@ runs:
         output parity "$(args destroy var-file var compact-warnings concise generate-config-out lock-timeout lock parallelism refresh-only refresh replace target)"
         output apply "$(args destroy "${apply_vars[@]}" backup compact-warnings concise lock-timeout lock parallelism refresh-only refresh replace state-out state target auto-approve)"
         output all "$(args workspace backend-config backend backup check compact-warnings concise destroy detailed-exitcode diff force-copy from-module generate-config-out get list lock-timeout lock lockfile migrate-state no-tests parallelism plugin-dir reconfigure recursive refresh-only refresh replace state-out state target test-directory upgrade var-file var write auto-approve)"
-        echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan" >> "$GITHUB_OUTPUT"
+        echo "path=$(sanitize "${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan")" >> "$GITHUB_OUTPUT"
 
         # Get PR number for different event triggers.
         if [[ -n "$INPUTS_PR_NUMBER" ]]; then
@@ -137,11 +160,12 @@ runs:
           esac
         fi
         pr_number="${pr_number:-0}"
+        pr_number="$(sanitize "$pr_number")"
         echo "pr=$pr_number" >> "$GITHUB_OUTPUT"
 
         # Identify the workflow run by MD5 hash of its distinguishing arguments.
         hash=$(args chdir workspace backend-config var-file var replace target destroy | sed 's/^/ /' | tr -d '\n' | md5sum)
-        name="${INPUTS_TOOL}-${pr_number}-${hash%% *}.tfplan"
+        name="$(sanitize "${INPUTS_TOOL}-${p
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

All changes are in action.yml. In the setup step I added a sanitize() helper (printf '%s' | tr -d '\n\r'). It is applied to every value written to GITHUB_ENV that comes from an input or the caller: GH_HOST, GH_REPO, GH_TOKEN, TF_CLI_ARGS, TF_WORKSPACE and GH_IDENTIFIER_NAME. It is also applied to the chdir, path, pr and name outputs. Where a value comes from a command (chdir), the command's result is saved to a variable first and sanitized afterwards, so a failing command still stops the step. The output() helper's fixed EOARGTFVIAPR delimiter is now random per call, taken from /dev/urandom. In the post step, command, summary, run_url and comment_id now go through sanitize. comment_id's jq result is captured with || true, because upstream ran jq inside echo and a jq failure never stopped the step. The result, diff and comment_body outputs still hold multi-line values, but each block now uses a random delimiter from /dev/urandom in place of the fixed EORESULTTFVIAPR, EODIFFTFVIAPR and EOCOMMENTTFVIAPR. This re-applies the previous harden's changes, with matching fixes added to the post step.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml 'post' step, the job= and check_id= writes to $GITHUB_OUTPUT now pass GH_CHECK_RUN_ID through the existing sanitize() helper (printf '%s' | tr -d '\n\r').

