<!-- markdownlint-disable -->

# Hardening Report: pypa--cibuildwheel/v4.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **pypa--cibuildwheel/v4.4.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The composite step 'cibw' (run block with a Python heredoc) writes values built from untrusted inputs (INPUT_PACKAGE from inputs.package/inputs.package-dir, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE, INPUT_ONLY) to $GITHUB_OUTPUT as `cmd-bash={cmd_bash}` and `cmd-pwsh={cmd_pwsh}`. The values go through shlex.join and pwsh_quote first, but neither removes CR/LF characters. An input that contains a newline can therefore end the line early and add arbitrary key=value output entries. No newline-stripping step (the equivalent of printf '%s' ... | tr -d '\n\r') runs before the write, and no random heredoc delimiter is used. Fix: strip or reject '\n' and '\r' in each input value (or in cmd_bash/cmd_pwsh) before writing, or write each value between delimiters generated from os.urandom/uuid4.

Locations:

- `action.yml:135`
- `action.yml:137`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index f4e1fb5..83edef4 100644
--- a/action.yml
+++ b/action.yml
@@ -111,16 +111,20 @@ runs:
 
         cibw_bin = [p for p in builder.bin_path.glob("cibuildwheel*") if p.stem == "cibuildwheel"][0]
 
+        def strip_nl(text):
+            # Remove newlines/carriage returns so values cannot inject extra GITHUB_OUTPUT lines
+            return str(text).replace("\n", "").replace("\r", "")
+
         # Build the command line
-        cmd_args = [str(cibw_bin), os.environ["INPUT_PACKAGE"]]
+        cmd_args = [strip_nl(cibw_bin), strip_nl(os.environ["INPUT_PACKAGE"])]
 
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
@@ -133,7 +137,7 @@ runs:
         cmd_pwsh = "& " + " ".join(pwsh_quote(arg) for arg in cmd_args)
 
         with open(os.environ["GITHUB_OUTPUT"], "at") as f:
-            f.write(f"prepend-path={clean_bin_path}\n")
+            f.write(f"prepend-path={strip_nl(clean_bin_path)}\n")
             f.write(f"cmd-bash={cmd_bash}\n")
             f.write(f"cmd-pwsh={cmd_pwsh}\n")
 

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

I put the previous harden's newline fix back into the 'cibw' step's Python heredoc in action.yml. A new strip_nl() helper removes \n and \r from the cibuildwheel binary path, INPUT_PACKAGE, INPUT_OUTPUT_DIR, INPUT_CONFIG_FILE and INPUT_ONLY before they go into the command line. It also cleans prepend-path, cmd-bash and cmd-pwsh where they are written to $GITHUB_OUTPUT, so no input can end an output line early and add its own key=value entries. A normal input that has no line breaks produces the same command as before. Nothing was run or tested; the changes were made by editing the file only.

