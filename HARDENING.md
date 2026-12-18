<!-- markdownlint-disable -->

# Hardening Report: pypa--cibuildwheel/v4.3.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pypa--cibuildwheel/v4.3.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step 'cibw' (an inline Python script run by bash) builds cmd-bash and cmd-pwsh from workflow-controlled inputs and writes them to $GITHUB_OUTPUT as single-line key=value entries. The inputs are package-dir, output-dir, config-file and only, read through INPUT_PACKAGE_DIR, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE and INPUT_ONLY. Newlines and carriage returns are never removed. shlex.join and pwsh_quote quote the values but leave embedded newlines in place. So an input that contains a newline adds extra output entries, for example a forged cmd-bash or prepend-path. Later steps then run cmd-bash with eval and cmd-pwsh with Invoke-Expression, and add prepend-path to PATH. Fix: strip '\n' and '\r' from every value before the write, or write each value between heredoc delimiters generated randomly on every run (e.g. with secrets.token_hex).

Locations:

- `action.yml:122`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index c280940..0976be4 100644
--- a/action.yml
+++ b/action.yml
@@ -98,16 +98,21 @@ runs:
 
         cibw_bin = [p for p in builder.bin_path.glob("cibuildwheel*") if p.stem == "cibuildwheel"][0]
 
+        def strip_nl(value):
+            # Remove newline / carriage-return characters so values cannot
+            # inject additional entries into $GITHUB_OUTPUT
+            return str(value).replace("\n", "").replace("\r", "")
+
         # Build the command line
-        cmd_args = [str(cibw_bin), os.environ["INPUT_PACKAGE_DIR"]]
+        cmd_args = [str(cibw_bin), strip_nl(os.environ["INPUT_PACKAGE_DIR"])]
 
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

In the 'cibw' step's inline Python script in action.yml, I put back the earlier fix: a strip_nl() helper that removes '\n' and '\r' from INPUT_PACKAGE_DIR, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE and INPUT_ONLY before they go into the command line. As a second guard, prepend-path, cmd-bash and cmd-pwsh are also passed through strip_nl() at the point they are written to $GITHUB_OUTPUT, so none of them can add extra output entries. Nothing else changes: the inputs are still read the same way and the commands are still quoted with shlex.join and pwsh_quote. Neither this nor the full action has been run or tested.

