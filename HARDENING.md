<!-- markdownlint-disable -->

# Hardening Report: pypa--cibuildwheel/v4.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pypa--cibuildwheel/v4.4.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step 'cibw' (an inline Python heredoc in a bash run: block) builds cmd_bash and cmd_pwsh from workflow-controlled inputs (inputs.package / inputs.package-dir, inputs.output-dir, inputs.config-file, inputs.only, passed in as INPUT_* env vars) and writes them to $GITHUB_OUTPUT with f.write(f"cmd-bash={cmd_bash}\n") and f.write(f"cmd-pwsh={cmd_pwsh}\n"). Newline and carriage-return characters are never removed first. shlex.join and pwsh_quote keep a newline inside the quotes, but it is still written as a real line break, so a value containing '\n' can add extra key=value lines to GITHUB_OUTPUT. The next steps run steps.cibw.outputs.cmd-bash with eval and cmd-pwsh with Invoke-Expression, so faking these outputs can lead to command execution. Fix: remove \n and \r from each input value (the equivalent of printf '%s' | tr -d '\n\r'), or reject values that contain them, before writing to GITHUB_OUTPUT.

Locations:

- `action.yml:135`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed the finding in action.yml, in the inline Python of the 'cibw' step. I added a `strip_nl()` helper that removes '\n' and '\r' from text. It is now applied to INPUT_PACKAGE, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE, INPUT_ONLY, the cibuildwheel binary path and prepend-path, before they are written to GITHUB_OUTPUT. That means cmd-bash, cmd-pwsh and prepend-path can no longer contain a line break, so they cannot add fake key=value lines. Nothing else changed: argument quoting and the steps that run the commands with eval / Invoke-Expression are as upstream had them. I haven't run the action or any tests after the change.

