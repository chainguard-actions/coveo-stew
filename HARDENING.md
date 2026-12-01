<!-- markdownlint-disable -->

# Hardening Report: coveo--stew/4.1.6

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **coveo--stew/4.1.6** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has composite steps that reference actions by mutable tag instead of a full commit SHA: 'uses: actions/checkout@v6' and 'uses: actions/setup-python@v6'.

Locations:

- `action.yml:53`
- `action.yml:54`

### github-env-injection (severity: high)

Step 'Target specific project by name' writes inputs.project-name (through env PROJECT_NAME) to $GITHUB_ENV without stripping newlines first: echo "STEW_CI_ARGS=$PROJECT_NAME --exact-match" >> $GITHUB_ENV. A value containing a newline can set any environment variable it wants. Fix: safe=$(printf '%s' "$PROJECT_NAME" | tr -d '\n\r') before the write.

Locations:

- `action.yml:91`

### github-env-injection (severity: high)

Step 'Target the project at the root of the repository' writes inputs.project-name (through env PROJECT_PATH) to $GITHUB_ENV without stripping newlines first: echo "STEW_CI_ARGS=$PROJECT_PATH" >> $GITHUB_ENV.

Locations:

- `action.yml:98`

### script-injection (severity: high)

Rule (a): step 'Run stew ci' puts an expression directly in the run script: 'stew ci ${{ env.STEW_CI_ARGS }}'. STEW_CI_ARGS comes from inputs.project-name, so the shell parses an attacker-controlled value. Pass it through env: and expand it in the shell instead.

Locations:

- `action.yml:104`

### script-injection (severity: high)

Rule (b): step 'Upgrade python tools and install pipx' expands the workflow-controlled env var PYTHON_EXEC (from inputs.python-exec) without quotes: '$PYTHON_EXEC -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check'.

Locations:

- `action.yml:67`

### script-injection (severity: high)

Rule (b): step 'poetry and stew' expands PYTHON_EXEC (from inputs.python-exec) without quotes on lines 77-79, e.g. '$PYTHON_EXEC -m pipx install "poetry$POETRY_VERSION"'.

Locations:

- `action.yml:77`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a0914a4..271d574 100644
--- a/action.yml
+++ b/action.yml
@@ -1,104 +1,108 @@
 name: stew ci
 description: Launch "stew ci" on a python project
-
 inputs:
-
   project-name:
     description: |
       When empty, all projects in the repository will be targeted.
       When set to a value starting with '.', the project at that path will be targeted.
       When set to any other string, only that project will be targeted.
     required: false
-    default: ''  # find and run all python projects
-
+    default: '' # find and run all python projects
   working-directory:
     description: The working directory where stew will run. Defaults to the root of the repository.
     required: false
     default: '.'
-
   python-version:
     description: The python version number, such as "3.10". See `actions/setup-python` for documentation.
     required: true
-
   poetry-version:
     description: The pip constraint when installing poetry.
     required: false
     default: "<2.0.0"
-
   coveo-stew-version:
     description: The pip constraint when installing coveo-stew.
     required: false
     default: "<5"
-
   run-stew:
     description: If not "true", `stew ci` will not be ran. This is a shortcut to checkout/setup-python/poetry/stew without running it.
     required: false
     default: "true"
-
   install-python:
     description: Can be set to false to skip installing python.
     required: false
     default: "true"
-
   python-exec:
     description: The name of the python executable
     required: false
     default: "python"
-
-
 runs:
   using: 'composite'
-
   steps:
     - uses: actions/checkout@v6
     - uses: actions/setup-python@v6
       if: inputs.install-python == 'true'
       with:
         python-version: ${{ inputs.python-version }}
-
     - name: Prepare pipx path
       shell: bash
       run: echo "$HOME/.local/bin" >> $GITHUB_PATH
-
     - name: Upgrade python tools and install pipx
       shell: bash
       env:
         PYTHON_EXEC: ${{ inputs.python-exec }}
-      run: $PYTHON_EXEC -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check
-
+      run: |
+        "$PYTHON_EXEC" -m pip install --upgrade pip wheel setuptools pipx --user --disable-pip-version-check
     - name: poetry and stew
       shell: bash
       env:
         POETRY_VERSION: ${{ inputs.poetry-version }}
         COVEO_STEW_VERSION: ${{ inputs.coveo-stew-version }}
         PYTHON_EXEC: ${{ inputs.python-exec }}
-
       run: |
-        $PYTHON_EXEC -m pipx install "poetry$POETRY_VERSION"
-        $PYTHON_EXEC -m pipx inject poetry poetry-plugin-export
-        $PYTHON_EXEC -m pipx install "coveo-stew$COVEO_STEW_VERSION"
-
+        "$PYTHON_EXEC" -m pipx install "poetry$POETRY_VERSION"
+        "$PYTHON_EXEC" -m pipx inject poetry poetry-plugin-export
+        "$PYTHON_EXEC" -m pipx install "coveo-stew$COVEO_STEW_VERSION"
     - name: Target all projects in the repository
       if: inputs.run-stew == 'true' && inputs.project-name == ''
       shell: bash
       run: echo "STEW_CI_ARGS=" >> $GITHUB_ENV
-
     - name: Target specific project by name
       if: inputs.run-stew == 'true' && inputs.project-name != '' && !startsWith(inputs.project-name, '.')
       shell: bash
       env:
         PROJECT_NAME: ${{ inputs.project-name }}
-      run: echo "STEW_CI_ARGS=$PROJECT_NAME --exact-match" >> $GITHUB_ENV
-
+      run: |
+        safe=$(printf '%s' "$PROJECT_NAME" | tr -d '\n\r')
+        echo "STEW_CI_ARGS=$safe --exact-match" >> $GITHUB_ENV
     - name: Target the project at the root of the repository
       if: inputs.run-stew == 'true' && startsWith(inputs.project-name, '.')
       shell: bash
       env:
         PROJECT_PATH: ${{ inputs.project-name }}
-      run: echo "STEW_CI_ARGS=$PROJECT_PATH" >> $GITHUB_ENV
-
+      run: |
+        safe=$(printf '%s' "$PROJECT_PATH" | tr -d '\n\r')
+        echo "STEW_CI_ARGS=$safe" >> $GITHUB_ENV
     - name: Run stew ci
       if: inputs.run-stew == 'true'
       shell: bash
       working-directory: ${{ inputs.w
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, script-injection, prior-fix

**Notes:**

Pinned actions/checkout and actions/setup-python to full commit SHAs. Values from project-name now have newlines stripped before being written to GITHUB_ENV. PYTHON_EXEC is quoted. 'stew ci' no longer has ${{ env.STEW_CI_ARGS }} inline: the script reads the env var and splits it with the guarded xargs form, which honours quotes the same way upstream's inline expression did. GITHUB_PATH/GITHUB_ENV paths are quoted. This re-applies the earlier harden's changes.

