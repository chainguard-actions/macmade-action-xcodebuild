<!-- markdownlint-disable -->

# Hardening Report: macmade--action-xcodebuild/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **macmade--action-xcodebuild/v1.0.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 62c3815..fa3af12 100644
--- a/action.yaml
+++ b/action.yaml
@@ -1,75 +1,85 @@
-name:           macmade - xcodebuild
-description:    GitHub Action for xcodebuild
-author:         macmade
+name: macmade - xcodebuild
+description: GitHub Action for xcodebuild
+author: macmade
 branding:
-    icon:       box
-    color:      blue
+  icon: box
+  color: blue
 runs:
-    using:      'composite'
-    steps:
-        
-        - name:     Xcode - Version
-          id:       xcodebuild-version
-          if:       ${{ matrix.run-config[ 'info' ] == 1 }}
-          shell:    bash
-          run:      xcode-select -p
-        
-        - name:     Xcode - SDKs
-          id:       xcodebuild-sdk
-          if:       ${{ matrix.run-config[ 'info' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:    ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:     ${{ matrix.run-config[ 'scheme' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -showsdks
-        
-        - name:     Xcode - Destinations
-          id:       xcodebuild-destinations
-          if:       ${{ matrix.run-config[ 'info' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:    ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:     ${{ matrix.run-config[ 'scheme' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -showdestinations
-        
-        - name:     Xcode - Build Settings
-          id:       xcodebuild-build-settings
-          if:       ${{ matrix.run-config[ 'info' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:    ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:     ${{ matrix.run-config[ 'scheme' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -showBuildSettings
-        
-        - name:     Xcode - Build
-          id:       xcodebuild-build
-          if:       ${{ matrix.run-config[ 'build' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:        ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:         ${{ matrix.run-config[ 'scheme' ] }}
-              CONFIGURATION:  ${{ matrix.run-config[ 'configuration' ] }}
-              DESTINATION:    ${{ matrix.run-config[ 'destination' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -configuration "$CONFIGURATION" -destination "$DESTINATION" -showBuildTimingSummary build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
-        
-        - name:     Xcode - Analyze
-          id:       xcodebuild-analyze
-          if:       ${{ matrix.run-config[ 'analyze' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:        ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:         ${{ matrix.run-config[ 'scheme' ] }}
-              CONFIGURATION:  ${{ matrix.run-config[ 'configuration' ] }}
-              DESTINATION:    ${{ matrix.run-config[ 'destination' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -configuration "$CONFIGURATION" -destination "$DESTINATION" -showBuildTimingSummary analyze CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
-        
-        - name:     Xcode - Test
-          id:       xcodebuild-test
-          if:       ${{ matrix.run-config[ 'test' ] == 1 }}
-          shell:    bash
-          env:
-              PROJECT:        ${{ matrix.run-config[ 'project' ] }}
-              SCHEME:         ${{ matrix.run-config[ 'scheme' ] }}
-              CONFIGURATION:  ${{ matrix.run-config[ 'configuration' ] }}
-              DESTINATION:    ${{ matrix.run-config[ 'destination' ] }}
-          run:      xcodebuild -project "$PROJECT" -scheme "$SCHEME" -configuration "$CONFIGURATION" -destination "$DESTINATION" -showBuildTimingSummary test CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO
+  using: 'composite'
+  steps:
+    - name: Xcode - Version
+      id: xcodebuild-version

... (truncated)
```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Notes:**

I checked action.yaml and made no changes because the problem is already fixed in the current file. No run: script contains a ${{ }} expression: every matrix.run-config value (project, scheme, configuration, destination) goes into the step's env: block and is read as a double-quoted shell variable. The only expressions left are in if: conditions, which no shell runs. There are no uses: references to pin, no container images, no scripts downloaded and run, and no writes to GITHUB_ENV or GITHUB_OUTPUT. The previous patch was cut off; the part I could see only reformats the YAML (indentation and spacing), and its env: blocks match the current file, so I didn't copy the formatting changes.

