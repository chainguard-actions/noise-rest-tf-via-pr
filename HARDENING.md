<!-- markdownlint-disable -->

# Hardening Report: noise-rest--tf-via-pr/v13.7.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **noise-rest--tf-via-pr/v13.7.10** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite 'setup' step writes workflow-controlled values to the special environment files without first running printf '%s' ... | tr -d '\n\r' on them. (1) The GITHUB_ENV block (lines 72-82) writes these values unsanitized: "GH_REPO=$GH_REPO" (github.repository), "GH_TOKEN=$GH_TOKEN" (inputs.token), "TF_CLI_ARGS=${TF_CLI_ARGS:+$TF_CLI_ARGS }-no-color" (inherited from the calling workflow) and "TF_WORKSPACE=$INPUTS_ARG_WORKSPACE" (env.TF_WORKSPACE || inputs.arg-workspace). A newline in any of them injects extra environment variables. (2) The output() helper (line 100) writes values built from inputs to GITHUB_OUTPUT between a FIXED heredoc delimiter: printf '%s<<EOARGTFVIAPR\n%s\nEOARGTFVIAPR\n'. An input that contains a line equal to 'EOARGTFVIAPR' ends the block early and injects outputs. (3) These GITHUB_OUTPUT writes are also unsanitized: echo "chdir=$(args chdir)" (line 109, from inputs.arg-chdir/working-directory), echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan" (line 117) and echo "pr=$pr_number" (line 142, from inputs.pr-number). (4) echo "GH_IDENTIFIER_NAME=$name" >> $GITHUB_ENV and echo "name=$name" >> $GITHUB_OUTPUT (lines 147-148) are unsanitized, and $name is built from inputs.tool.

Locations:

- `action.yml:59`
- `action.yml:76`
- `action.yml:77`
- `action.yml:78`
- `action.yml:81`
- `action.yml:100`
- `action.yml:109`
- `action.yml:117`
- `action.yml:142`
- `action.yml:147`

### github-env-injection (severity: high)

The composite 'post' step writes values derived from inputs and workflow data to GITHUB_OUTPUT in ways that fail this check. (1) Three multi-line writes use FIXED heredoc delimiters instead of random ones: 'result<<EORESULTTFVIAPR' (console output of the TF command, which inputs drive), 'diff<<EODIFFTFVIAPR', and 'comment_body<<EOCOMMENTTFVIAPR'. The comment body directly contains inputs.comment-pos-1..6, so a line equal to the delimiter ends the block early and injects arbitrary outputs. (2) echo "command=$command" is only stripped with tr -d '\n', not the required printf '%s' | tr -d '\n\r'. The command contains input-derived arguments. (3) echo "summary=$summary" and echo "run_url=$run_url" are written unsanitized; run_url contains GH_SERVER_URL and GH_REPO from the github context.

Locations:

- `action.yml:359`
- `action.yml:372`
- `action.yml:377`
- `action.yml:381`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 08ec9ee..53d5fb9 100644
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
@@ -97,7 +115,8 @@ runs:
           for value in "${values[@]}"; do arg[$name]+="-$name=$value"$'\n'; done
         done
         args() { for name; do printf '%s' "${arg[$name]}"; done; }
-        output() { printf '%s<<EOARGTFVIAPR\n%s\nEOARGTFVIAPR\n' "$1" "$2" >> "$GITHUB_OUTPUT"; }
+        EOARG="EOARG_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"
+        output() { printf '%s<<%s\n%s\n%s\n' "$1" "$EOARG" "$2" "$EOARG" >> "$GITHUB_OUTPUT"; }
 
         # OpenTofu supports variables during init and validate.
         tofu_vars=()
@@ -106,7 +125,8 @@ runs:
         apply_vars=()
         if [[ -n "${arg[auto-approve]}" ]]; then apply_vars=(var-file var); fi
 
-        echo "chdir=$(args chdir)" >> "$GITHUB_OUTPUT"
+        chdir_arg="$(args chdir)"
+        echo "chdir=$(sanitize "$chdir_arg")" >> "$GITHUB_OUTPUT"
         output fmt "$(args check diff list recursive write)"
         output init "$(args backend-config backend "${tofu_vars[@]}" force-copy from-module get lock-timeout lock lockfile migrate-state plugin-dir reconfigure test-directory upgrade)"
         output validate "$(args "${tofu_vars[@]}" no-tests test-directory)"
@@ -114,7 +134,7 @@ runs:
         output parity "$(args destroy var-file var compact-warnings concise generate-config-out lock-timeout lock parallelism refresh-only refresh replace target)"
         output apply "$(args destroy "${apply_vars[@]}" backup compact-warnings concise lock-timeout lock parallelism refresh-only refresh replace state-out state target auto-approve)"
         output all "$(args workspace backend-config backend backup check compact-warnings concise destroy detailed-exitcode diff force-copy from-module generate-config-out get list lock-timeout lock lockfile migrate-state no-tests parallelism plugin-dir reconfigure recursive refresh-only refresh replace state-out state target test-directory upgrade var-file var write auto-approve)"
-        echo "path=${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan" >> "$GITHUB_OUTPUT"
+        echo "path=$(sanitize "${INPUTS_ARG_CHDIR:+$INPUTS_ARG_CHDIR/}tfplan")" >> "$GITHUB_OUTPUT"
 
         # Get PR number for different event triggers.
         if [[ -n "$INPUTS_PR_NUMBER" ]]; then
@@ -139,11 +159,13 @@ runs:
           esac
         fi
         pr_number="${pr_number:-0}"
+        pr_number="$(sanitize "$pr_number")"
         echo "pr=$pr_number" >> "$GITHUB_OUTPUT"
 
         # Identify the workflow run by MD5 hash of its distinguishing arguments.
         hash=$(args chdir workspace backend-config var-file var replace target destroy | sed 's/^/ /' | tr -d '\n' | md5sum)
         name="${INPUTS_TOOL}-${pr_number}-${hash%% *}.tfplan"
+        name="$(sanitize "$name")"
        
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I fixed the findings in action.yml. Nothing was run or tested.

Setup step:
- Added a sanitize() helper that runs printf '%s' | tr -d '\n\r'.
- It is applied to GH_HOST, GH_REPO, GH_TOKEN, TF_CLI_ARGS and TF_WORKSPACE before they go into GITHUB_ENV.
- It is applied to the chdir, path, pr and name outputs and to GH_IDENTIFIER_NAME. The chdir value is now saved to a variable before sanitize runs on it.
- The output() helper now uses a delimiter made from 16 random bytes of /dev/urandom instead of the fixed EOARGTFVIAPR.

Post step:
- result, diff and comment_body still keep all their lines. Their fixed delimiters are replaced with ones made from 16 random bytes of /dev/urandom, created once per run.
- command, summary, run_url, job, check_id and comment_id are now sanitized before they go into GITHUB_OUTPUT.
- The comment_id lookup is now saved first with '|| true', so a jq failure still doesn't stop the step, as in upstream.

These changes repeat the previous harden's fixes.

