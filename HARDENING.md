<!-- markdownlint-disable -->

# Hardening Report: coveo--stew/5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **coveo--stew/5.0** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite steps reference actions by mutable tag rather than a full commit SHA: 'uses: actions/checkout@v7' and 'uses: actions/setup-python@v7'.

Locations:

- `action.yml:53`
- `action.yml:54`

### script-injection (severity: high)

Rule (a): the 'Run stew ci' step puts an expression straight into the run script: 'run: stew ci ${{ env.STEW_CI_ARGS }}'. STEW_CI_ARGS comes from inputs.project-name by way of GITHUB_ENV, and it also inherits from the calling workflow, so its value is substituted into the shell script before the shell runs.

Locations:

- `action.yml:104`

### script-injection (severity: high)

Rule (b): in 'Upgrade python tools and install pipx', the env var PYTHON_EXEC comes from inputs.python-exec and is expanded unquoted: 'run: $PYTHON_EXEC -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check'.

Locations:

- `action.yml:67`

### script-injection (severity: high)

Rule (b): in 'poetry and stew', the env var PYTHON_EXEC comes from inputs.python-exec and is expanded unquoted on each line, e.g. '$PYTHON_EXEC -m pipx install "poetry$POETRY_VERSION"', '$PYTHON_EXEC -m pipx inject poetry poetry-plugin-export', '$PYTHON_EXEC -m pipx install "coveo-stew$COVEO_STEW_VERSION"'.

Locations:

- `action.yml:77`
- `action.yml:78`
- `action.yml:79`

### github-env-injection (severity: high)

The 'Target specific project by name' step writes PROJECT_NAME (from inputs.project-name) to GITHUB_ENV without stripping newlines first: 'echo "STEW_CI_ARGS=$PROJECT_NAME --exact-match" >> $GITHUB_ENV'. A value containing a newline can inject arbitrary environment variables.

Locations:

- `action.yml:91`

### github-env-injection (severity: high)

The 'Target the project at the root of the repository' step writes PROJECT_PATH (from inputs.project-name) to GITHUB_ENV without stripping newlines first: 'echo "STEW_CI_ARGS=$PROJECT_PATH" >> $GITHUB_ENV'.

Locations:

- `action.yml:98`

### github-env-injection (severity: high)

The 'Prepare pipx path' step writes the inherited process env var HOME to GITHUB_PATH without stripping newlines first: 'echo "$HOME/.local/bin" >> $GITHUB_PATH'. A composite action inherits env from the calling workflow, so HOME counts as workflow-controlled under this check.

Locations:

- `action.yml:61`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f22843f..bbaa671 100644
--- a/action.yml
+++ b/action.yml
@@ -50,21 +50,40 @@ runs:
   using: 'composite'
 
   steps:
     - uses: actions/checkout@v7
     - uses: actions/setup-python@v7
       if: inputs.install-python == 'true'
       with:
         python-version: ${{ inputs.python-version }}
 
     - name: Prepare pipx path
       shell: bash
-      run: echo "$HOME/.local/bin" >> $GITHUB_PATH
+      run: |
+        safe_home=$(printf '%s' "$HOME" | tr -d '\n\r')
+        printf '%s\n' "$safe_home/.local/bin" >> "$GITHUB_PATH"
 
     - name: Upgrade python tools and install pipx
       shell: bash
       env:
         PYTHON_EXEC: ${{ inputs.python-exec }}
-      run: $PYTHON_EXEC -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check
+      run: '"$PYTHON_EXEC" -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check'
 
     - name: poetry and stew
       shell: bash
@@ -74,9 +93,9 @@ runs:
         PYTHON_EXEC: ${{ inputs.python-exec }}
 
       run: |
-        $PYTHON_EXEC -m pipx install "poetry$POETRY_VERSION"
-        $PYTHON_EXEC -m pipx inject poetry poetry-plugin-export
-        $PYTHON_EXEC -m pipx install "coveo-stew$COVEO_STEW_VERSION"
+        "$PYTHON_EXEC" -m pipx install "poetry$POETRY_VERSION"
+        "$PYTHON_EXEC" -m pipx inject poetry poetry-plugin-export
+        "$PYTHON_EXEC" -m pipx install "coveo-stew$COVEO_STEW_VERSION"
 
     - name: Target all projects in the repository
       if: inputs.run-stew == 'true' && inputs.project-name == ''
@@ -88,17 +107,28 @@ runs:
       shell: bash
       env:
         PROJECT_NAME: ${{ inputs.project-name }}
-      run: echo "STEW_CI_ARGS=$PROJECT_NAME --exact-match" >> $GITHUB_ENV
+      run: |
+        safe=$(printf '%s' "$PROJECT_NAME" | tr -d '\n\r')
+        echo "STEW_CI_ARGS=$safe --exact-match" >> "$GITHUB_ENV"
 
     - name: Target the project at the root of the repository
       if: inputs.run-stew == 'true' && startsWith(inputs.project-name, '.')
       shell: bash
       env:
         PROJECT_PATH: ${{ inputs.project-name }}
-      run: echo "STEW_CI_ARGS=$PROJECT_PATH" >> $GITHUB_ENV
+      run: |
+        safe=$(printf '%s' "$PROJECT_PATH" | tr -d '\n\r')
+        echo "STEW_CI_ARGS=$safe" >> "$GITHUB_ENV"
 
     - name: Run stew ci
       if: inputs.run-stew == 'true'
       shell: bash
       working-directory: ${{ inputs.working-directory }}
-      run: stew ci ${{ env.STEW_CI_ARGS }}
+      run: |
+        args=()
+        if [ -n "$STEW_CI_ARGS" ]; then
+          printf '%s' "$STEW_CI_ARGS" | xargs -r true >/dev/null   # fails on an unmatched quote
+          while IFS= read -r -d '' t; do args+=("$t"); done \
+            < <(printf '%s' "$STEW_CI_ARGS" | xargs -r sh -c 'printf "%s\0" "$@"' sh)
+        fi
+        stew ci "${args[@]}"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection, prior-fix

**Notes:**

Pinned actions/checkout and actions/setup-python to full v7 commit SHAs. Quoted $PYTHON_EXEC in the pip and pipx steps. Removed newlines from PROJECT_NAME, PROJECT_PATH and HOME before writing them to GITHUB_ENV or GITHUB_PATH, and quoted the file paths. Took ${{ env.STEW_CI_ARGS }} out of the 'Run stew ci' script. The step now reads $STEW_CI_ARGS from the environment and splits it into an array, honouring quotes the way upstream's pasted expression did. A guard makes an unmatched quote fail the step. This re-applies the previous harden's patch. I have not run the action.

