<!-- markdownlint-disable -->

# Hardening Report: pypa--cibuildwheel/v4.3.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pypa--cibuildwheel/v4.3.4** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'cibw' (composite action, bash run block running an embedded Python heredoc) builds `cmd-bash` and `cmd-pwsh` from the workflow-controlled inputs package-dir, output-dir, config-file and only (passed in via INPUT_PACKAGE_DIR, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE and INPUT_ONLY). It then writes them to $GITHUB_OUTPUT as single-line `key=value` entries: `f.write(f"cmd-bash={cmd_bash}\n")` and `f.write(f"cmd-pwsh={cmd_pwsh}\n")`. Neither shlex.join nor pwsh_quote removes newline or carriage-return characters, and no random heredoc delimiter is used. An input containing a newline can therefore add arbitrary output entries. Because cmd-pwsh is written after cmd-bash, an injected `cmd-bash=<command>` line overrides the real value, and the next step runs it with `eval "$CIBW_CMD_BASH"`. That is command execution. The PowerShell step's `Invoke-Expression` can be hijacked the same way. Fix: strip or reject '\n' and '\r' in every value before writing it, or write multi-line values between delimiters generated from a cryptographically secure random source.

Locations:

- `action.yml:127`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c280940..4dbc64b 100644
--- a/action.yml
+++ b/action.yml
@@ -98,16 +98,20 @@ runs:
 
         cibw_bin = [p for p in builder.bin_path.glob("cibuildwheel*") if p.stem == "cibuildwheel"][0]
 
+        def strip_nl(value):
+            # Remove newlines/carriage returns so values cannot inject GITHUB_OUTPUT lines
+            return str(value).replace("\n", "").replace("\r", "")
+
         # Build the command line
-        cmd_args = [str(cibw_bin), os.environ["INPUT_PACKAGE_DIR"]]
+        cmd_args = [strip_nl(cibw_bin), strip_nl(os.environ["INPUT_PACKAGE_DIR"])]
 
-        if output_dir := os.environ.get("INPUT_OUTPUT_DIR"):
+        if output_dir := strip_nl(os.environ.get("INPUT_OUTPUT_DIR", "")):
             cmd_args += ["--output-dir", output_dir]
 
-        if config_file := os.environ.get("INPUT_CONFIG_FILE"):
+        if config_file := strip_nl(os.environ.get("INPUT_CONFIG_FILE", "")):
             cmd_args += ["--config-file", config_file]
 
-        if only := os.environ.get("INPUT_ONLY"):
+        if only := strip_nl(os.environ.get("INPUT_ONLY", "")):
             cmd_args += ["--only", only]
 
         cmd_bash = shlex.join(cmd_args)

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I re-applied the earlier fix in action.yml. The embedded Python script now has a `strip_nl` helper that removes '\n' and '\r'. It runs on the package-dir, output-dir, config-file and only inputs and on the cibuildwheel binary path before the command lines are built. It also runs again on prepend-path, cmd-bash and cmd-pwsh as they are written to $GITHUB_OUTPUT. That stops anyone adding extra output entries, including an injected cmd-bash or cmd-pwsh line that the next step would run with eval or Invoke-Expression. Nothing has been run or tested. Inputs without line breaks give the same command as before. A newline inside an input is removed, not rejected, so that value runs with the newline taken out.

