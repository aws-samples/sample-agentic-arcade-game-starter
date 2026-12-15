# Agentic Arcade GameLift Streams Deployment Steering

This steering document adds optional Windows packaging and Amazon GameLift Streams deployment guidance to the Agentic Arcade game project. It is additive to `.kiro/steering/vertical-shooter-implementation.md`; Kiro MUST preserve that original implementation steering file rather than replacing or rewriting it.

## Scope and Precedence

- The original vertical-shooter steering owns gameplay mechanics, scene architecture, and general browser-game implementation.
- This steering owns deployment compatibility, secure Electron packaging, package validation, private Amazon S3 upload, and Amazon GameLift Streams operations.
- Kiro MUST apply the project-wide compatibility requirements below during implementation so the optional deployment path remains available later.
- Kiro MUST NOT package the game, upload artifacts, or create AWS resources until the user explicitly asks for the corresponding packaging or deployment step.
- If the original steering conflicts with this steering on deployment compatibility, this steering takes precedence. In particular, use a 1280x720 logical game surface instead of the original 800x600 default, use relative production asset paths, and preserve the secure Electron requirements below.
- User instructions for the current game may refine visual design and gameplay, but Kiro MUST NOT weaken the security, ownership, or validation controls in this steering without explicit approval.

## Project-Wide Deployment Compatibility

Kiro MUST keep the browser game compatible with the optional Windows streaming path:

- Use a 16:9 logical game surface. A 1280x720 Phaser base size with `FIT` and `CENTER_BOTH` is the default because it keeps stable gameplay coordinates while filling a 1920x1080 stream without stretching.
- Make the page and game container fill the browser viewport without margins or scrollbars, while keeping the canvas centered and completely visible on smaller viewports.
- Configure Vite production output with `base: './'` so packaged assets resolve from the Electron application origin. Keep development-server paths configurable for the user's environment.
- Keep browser assets, scripts, and media self-contained. The packaged game MUST NOT depend on remote code or an external content origin.
- Pin Phaser, TypeScript, and Vite in `package.json`, commit the resolved `package-lock.json`, and use `npm ci` so browser builds remain reproducible before and after packaging.
- Avoid native Node.js modules because Linux-to-Windows cross-packaging cannot reliably reuse host-built native binaries.
- Keep browser preview as the primary interactive development test. Do not add Wine or a virtual desktop solely to imitate the managed Windows runtime.
- When packaging is requested, add `electron/main.cjs`, `scripts/package-electron.mjs`, `scripts/validate-electron-package.mjs`, exact Electron development dependencies, and a `package:gamelift` npm script. These files supplement the original project structure.
- Update `README.md` with browser preview and Windows packaging commands. Create `DEPLOYMENT.md` with the package layout, private S3 upload, GameLift Streams workflow, educational AWS CLI equivalents, and a Mermaid architecture diagram.

## Packaging and Streaming Workflow

The following rules apply when the user asks Kiro to package or deploy the finished game. Kiro MUST NOT create AWS resources during initial game implementation unless the user explicitly asks for deployment.

### Deployment Decision Gate

Before changing AWS, Kiro MUST inspect the current project and identity, then ask the user to choose whether to reuse or create each foundational resource:

- Private S3 artifact bucket
- Optional application-log bucket when log export is requested
- GameLift Streams stream group
- GameLift Streams application

Kiro MUST also confirm the S3 default encryption mode and KMS key when applicable, whether to configure application-log paths and an output bucket, the target AWS account, control plane Region, stream locations, stream class, per-location capacity, resource tags, and cleanup ownership. It MUST NOT infer that resources already exist or assume permission to create them.

If the AWS CLI is unavailable, Kiro MUST stop, explain the supported installation or console alternatives, and obtain approval before installing software. If credentials are unavailable or expired, Kiro MUST guide the user through an appropriate short-lived sign-in flow. It MUST NOT request access keys, secret keys, or session tokens in chat or store credentials in project files.

Kiro MUST use current AWS documentation and read-only service APIs to verify service availability, stream-class support, streaming locations, and relevant quotas in the selected Region before proposing resource creation.

Kiro MUST explain the cost implications before provisioning. S3 incurs storage and request charges. GameLift Streams applications incur storage charges while retained. Stream-group cost depends on stream class and allocated capacity: always-on and target-idle capacity are continuously billable, while maximum capacity can be allocated in response to stream requests and billed until released. Kiro MUST show a resource plan and receive confirmation before creating or resizing resources.

A GameLift Streams application is an immutable import of one S3 source version. If the user wants to deploy the package just built, Kiro SHOULD create a new application unless the user supplies an existing application and confirms that it already represents the same build.

### Development Runtime Model

- Kiro may run in a local or remote development environment. It MUST use paths and tools available in the current workspace rather than assume access to another machine's filesystem.
- Kiro MUST use the browser build for interactive development and gameplay testing.
- A development server MUST bind to loopback by default. If a remote environment provides an authenticated preview proxy, Kiro MUST preserve that authentication path and MUST NOT publish an unauthenticated port or widen network ingress.
- Kiro MUST NOT install a remote desktop, VNC server, Wine, or Xvfb solely to imitate the managed Windows runtime.
- If a compatible Windows development environment is available, Kiro MAY run the packaged application locally. Otherwise, GameLift Streams is the first complete Windows runtime integration test; Kiro MUST emit non-sensitive startup and load-failure diagnostics and use GameLift status evidence if that test fails.
- Kiro MAY run automated browser tests against the Vite build, but the user MUST still play the game and assess controls, difficulty, audio, and presentation.

### 1080p Acceptance Criteria

Before packaging, Kiro MUST verify all of the following:

- Phaser uses a 1280×720 base game size with `FIT` and `CENTER_BOTH`, or an equivalent tested 16:9 strategy, without stretching the scene.
- At a 1920×1080 browser viewport, the canvas display bounds fill the 16:9 viewport even though the Phaser backing size remains 1280×720.
- The canvas remains centered and completely visible when the browser viewport is smaller than 1920×1080.
- The GameLift virtual monitor is explicitly configured to 1920×1080; Kiro MUST explain that delivered video can adapt downward when client network conditions require it.
- HUD text, health, score, level, and powerup indicators remain inside the safe area.
- Browser zoom is not used to simulate 1080p support.
- Keyboard input and audio work after a user gesture.
- A production `npm run build` succeeds and the generated `dist/index.html` resolves its scripts and assets with relative paths.

Kiro MUST fix failures before packaging. Packaging does not repair rendering, input, or asset-path defects.

### Pinned Packaging Toolchain

Kiro MUST use this reproducible packaging baseline unless the user explicitly approves a version update:

- Node.js 22.12.0 or newer
- npm with `package-lock.json`; Kiro MUST run `npm ci` before build and packaging validation
- Electron `45.7.0`
- `@electron/packager` `20.3.1`
- Windows platform identifier `win32`
- x86-64 architecture identifier `x64`

Kiro MUST add Electron and Electron Packager as exact `devDependencies`, without `^` or `~`, and MUST record their resolved versions in `package-lock.json`. Kiro MUST NOT add native Node modules because cross-platform native binaries require target-specific compilation and make Linux-to-Windows packaging unreliable.

### Secure Electron Main Process

Kiro MUST create `electron/main.cjs` as a small main process that loads only the packaged Vite output. The `BrowserWindow` MUST use:

```javascript
webPreferences: {
  nodeIntegration: false,
  contextIsolation: true,
  sandbox: true,
  webSecurity: true,
  allowRunningInsecureContent: false,
  backgroundThrottling: false,
  devTools: false,
  spellcheck: false,
  webviewTag: false,
}
```

The Electron wrapper MUST also:

- Create a 1920×1080 fullscreen window with a suitable background color. This window size is separate from the 1280×720 Phaser base size and the GameLift virtual-monitor setting.
- Load only packaged `dist/` content. A registered application protocol is preferred; if `file://` is used, the page MUST include a restrictive Content Security Policy and MUST NOT load remote scripts, frames, media, or network APIs.
- Set a restrictive Content Security Policy with `default-src 'self'`, `object-src 'none'`, `frame-src 'none'`, and `base-uri 'none'`; allow only the minimum `img-src`, `media-src`, `style-src`, and `connect-src` values the tested game requires.
- Reject every renderer permission request and permission check.
- Deny creation of new windows.
- Prevent navigation away from the packaged application origin.
- Omit preload scripts and IPC bridges because this game does not need privileged renderer access.
- Keep Chromium sandboxing enabled.
- Keep TLS validation and web security enabled.
- Exit when the game window closes.

Kiro MUST NOT use `--no-sandbox`, disable web security, ignore certificate errors, enable Node integration, or expose arbitrary host APIs to the renderer. Those shortcuts expand the effect of a renderer compromise and are not acceptable fixes.

### Deterministic Windows Packaging

Kiro MUST create `scripts/package-electron.mjs`, `scripts/validate-electron-package.mjs`, and a `package:gamelift` npm script. The packaging workflow MUST:

1. Verify the supported Node.js version and run `npm ci` from `package-lock.json`.
2. Run the production browser build and all project tests.
3. Remove and recreate only `build/electron/staging/`; it MUST NOT remove a previously accepted release.
4. Copy `dist/`, the `electron/` directory, and a minimal runtime `package.json` into staging. The runtime manifest MUST define `name`, `productName`, `version`, `private: true`, and `main: 'electron/main.cjs'`.
5. Invoke `@electron/packager` with `platform: 'win32'`, `arch: 'x64'`, the pinned Electron version, and `asar: true`.
6. Write the unpacked application to `build/electron/releases/<build-id>/<ProductName>-win32-x64/` without deleting older accepted releases.
7. Run `scripts/validate-electron-package.mjs` automatically and report success only when it exits zero.
8. Print the application directory and relative `.exe` launch path.

The GameLift Streams artifact MUST be the unpacked Windows application directory. Kiro MUST NOT create an installer because GameLift Streams launches the packaged executable directly. Kiro MUST NOT use a Linux archive, Bash launcher, macOS application bundle, Wine prefix, Docker image, or locally signed installer.

### Package Validation

Kiro MUST implement the following deterministic checks in `scripts/validate-electron-package.mjs`. The script MUST exit nonzero on failure, identify the failed check, and run automatically as part of `npm run package:gamelift`:

- The expected `.exe` exists at the package root.
- The executable is a Windows x86-64 PE executable.
- `resources/app.asar` exists.
- Electron runtime DLLs, locale data, Chromium resources, and required package files exist.
- The package does not contain `.git`, `.kiro`, `.env`, credentials, source-control metadata, unrelated build output, source documentation, or development notes.
- The package contains no absolute paths tied to the Kiro workspace.
- The packaged `app.asar` contains the production game and secure main process.
- The browser build and all project tests still pass.

Kiro MUST stop with the exact failing check if validation fails. It MUST diagnose the root cause before changing dependencies or security controls.

### Deployment Discovery and Resource Plan

Before using AWS, Kiro MUST obtain or discover these values and show them to the user for confirmation:

- AWS account ID and authenticated principal
- GameLift Streams control plane Region
- Whether to reuse or create the private artifact bucket
- Bucket name and unique application artifact prefix
- Whether to reuse or create the GameLift Streams application
- Whether to reuse or create the stream group
- Stream class, one or more stream locations, and per-location capacity when creating a group
- Resource tags and cleanup owner

Kiro MAY read values from user input, environment variables, or project configuration, but it MUST NOT assume a specific parameter-store path or deployment platform. Missing values require a question, not a guess. Kiro MUST use `aws sts get-caller-identity` to verify the active AWS account and pass the confirmed `--region` to every S3, CloudFormation, and GameLift Streams command.

For an existing bucket, Kiro MUST:

- call `s3api head-bucket` with `--expected-bucket-owner` set to the confirmed account ID;
- verify that the bucket Region equals the confirmed control plane Region;
- verify encryption, versioning, Object Ownership, and all four S3 Block Public Access settings;
- record whether default encryption is SSE-S3 or SSE-KMS and, for SSE-KMS, verify the confirmed principal and key policy permit object encryption and decryption; and
- verify no lifecycle rule can transition the release prefix before the application reaches `READY`.

For an existing stream group, Kiro MUST:

- verify the stream-group ARN account and Region match the confirmed identity and control plane Region;
- verify the group is `ACTIVE`, its stream class supports the Windows application, and every requested location is active;
- distinguish always-on, target-idle, and maximum capacity and explain their cost and startup-time tradeoffs; and
- avoid changing class, capacity, or locations unless the user explicitly requests and confirms the change.

For an existing application, Kiro MUST verify it is `READY`, belongs to the confirmed account and Region, uses the required Windows runtime, and represents the intended build. S3 changes do not update an existing application.

Kiro MUST verify that GameLift Streams supports the selected Region, stream class, runtime, and locations using current service documentation or read-only service APIs. It MUST NOT guess identifiers, rely on an unconfirmed ambient default Region, or use resources from another account or Region.

### Optional Infrastructure Provisioning

If the user chooses new infrastructure, Kiro MUST prefer infrastructure as code. It SHOULD create a CloudFormation template containing only the S3 bucket or buckets and `AWS::GameLiftStreams::StreamGroup` that the user chose to create, review the change with the user, and deploy the stack in the confirmed control plane Region with termination protection enabled. It MUST verify termination protection after creation.

The S3 bucket definition MUST:

- omit a fixed physical name unless the user requires one;
- enable all four S3 Block Public Access settings;
- use Bucket owner enforced Object Ownership;
- enable versioning and the confirmed default encryption mode, using SSE-S3 unless the user requires an SSE-KMS key;
- deny non-TLS requests with `aws:SecureTransport`;
- use `DeletionPolicy: Retain` and `UpdateReplacePolicy: Retain`; and
- output the bucket name for the upload workflow.

If application-log export is selected and no suitable log bucket exists, Kiro SHOULD provision a separate private log bucket with encryption, versioning, Block Public Access, an approved retention lifecycle, and a bucket policy granting `gameliftstreams.amazonaws.com` only `s3:PutObject` on the log prefix with `aws:SourceAccount` set to the confirmed account. It MUST output the log bucket URI for application creation.

For persistent environments, Kiro MUST recommend CloudTrail S3 data events and CloudWatch monitoring for asset access and failures, explain their additional cost, and record the user's observability decision.

The stream-group definition MUST:

- use a Windows Server 2022-compatible stream class selected by the user after comparing cost and workload needs;
- configure at least one supported location, including the primary control plane Region;
- use confirmed `AlwaysOnCapacity`, `MaximumCapacity`, and `TargetIdleCapacity` values that satisfy stream-class tenancy multiples and account quotas;
- omit `DefaultApplication` until an application exists, unless the user supplies a `READY` application;
- tag the resource for project ownership and cost allocation; and
- output the stream-group ID and ARN.

If native CloudFormation support is unavailable in the selected Region or toolchain, Kiro MAY use `create-stream-group` only after explaining the fallback and recording the exact configuration for reproducibility. It MUST poll `get-stream-group` until status is `ACTIVE` and stop on `ERROR` with `StatusReason`.

Kiro MUST use the confirmed locations when creating a stream URL. When multiple locations are selected, it SHOULD explain their reliability tradeoffs without speculating about service capacity.

### Private S3 Upload

Unless the user confirmed that an existing `READY` application already represents the exact package, Kiro MUST upload the unpacked application as individual objects under a unique prefix in the confirmed or newly created private artifact bucket:

```bash
aws s3 sync \
  "build/electron/releases/<build-id>/<ProductName>-win32-x64/" \
  "s3://<artifact-bucket>/<artifact-prefix>/" \
  --storage-class STANDARD \
  --no-follow-symlinks \
  --region "<control-plane-region>"
```

Immediately before upload, Kiro MUST recheck the bucket owner, Region, all four S3 Block Public Access settings, and default encryption. The sync command SHOULD rely on the verified bucket default encryption. If the user explicitly selected SSE-KMS and the bucket does not enforce that key by default, Kiro MAY add `--sse aws:kms --sse-kms-key-id <confirmed-key-id>` only after validating IAM and key-policy access.

After upload, Kiro MUST verify that public access remains blocked, every uploaded object reports the `STANDARD` storage class, and object encryption matches the confirmed bucket policy. Kiro MUST also verify that no lifecycle rule can transition the release prefix before the application reaches `READY`. Kiro MUST NOT add public ACLs, public bucket policies, or public website hosting.

Kiro MUST NOT upload a ZIP, TAR, or installer as the GameLift application source. Amazon GameLift Streams requires the application files in an uncompressed S3 folder. Kiro MUST list the uploaded objects and verify the executable before creating the application.

### Create or Reuse the Windows GameLift Streams Application

If the user selected an existing application and Kiro verified that it represents the intended build, Kiro MUST retain its identifier and skip application creation. Otherwise, Kiro MUST create a new application only after upload verification. The application MUST use Microsoft Windows Server 2022. Kiro MUST use the confirmed application tags; if the user supplied none, it MAY propose `Project=AgenticArcade` and wait for confirmation. The equivalent command is:

```bash
aws gameliftstreams create-application \
  --description "<game-name> <build-id>" \
  --runtime-environment 'Type=WINDOWS,Version=2022' \
  --executable-path "<ProductName>.exe" \
  --application-source-uri "s3://<artifact-bucket>/<artifact-prefix>/" \
  --tags "$CONFIRMED_APPLICATION_TAGS" \
  --region "<control-plane-region>"
```

If the user requested application-log collection, Kiro MUST add the confirmed `ApplicationLogPaths` and `ApplicationLogOutputUri` using current API or CLI syntax. The log bucket must belong to the same AWS account, and its policy must grant `gameliftstreams.amazonaws.com` only the required write access with `aws:SourceAccount` protection. If logging is not configured, Kiro MUST say so and MUST qualify later references as "application logs when available."

For a new application, Kiro MUST retain the returned application ID and poll `get-application --region <control-plane-region>` until the application is `READY`. It MUST stop and report `StatusReason` if the application reaches `ERROR`. Replacing objects in S3 does not update an existing application, so a changed build requires a new application.

### Associate and Test the Application

After the application is `READY`, Kiro MUST inspect the confirmed existing or newly created stream group's associated applications. If the application is not already associated, Kiro MUST associate it:

```bash
aws gameliftstreams associate-applications \
  --identifier "<stream-group-id>" \
  --application-identifiers "<application-id>" \
  --region "<control-plane-region>"
```

Kiro MUST verify the association before creating a stream URL. It MUST poll `get-application` until `ReplicationStatuses` reports `COMPLETED` for every confirmed location and re-check that those stream-group location states remain active. A stream URL SHOULD be short-lived, limited-use, and explicitly configured for a 1920x1080 virtual monitor:

```bash
aws gameliftstreams create-stream-url \
  --identifier "<stream-group-id>" \
  --application-identifier "<application-id>" \
  --protocol WebRTC \
  --url-expires-after-minutes 120 \
  --usage-limit 5 \
  --locations "<location-1>" "<location-2>" \
  --display-configuration 'Resolution={Width=1920,Height=1080}' \
  --description "Agentic Arcade test stream" \
  --region "<control-plane-region>"
```

Kiro MUST replace the location placeholders with the confirmed location list, using one or more locations supported by the stream group. A stream URL is an unauthenticated bearer URL. Kiro MUST NOT commit it, write it into project documentation, or expose it beyond the user who created it.

The user MUST complete at least one full streamed Windows runtime test in every configured location before deployment can pass. The test MAY use the limited-use stream URL or the Amazon GameLift Streams console **Test stream** workflow. If the console offers one location selector, test each configured location in a separate session and enable **Show Stats** in each. The streamed acceptance check MUST cover:

- Application startup without a blank window
- A 1920×1080 virtual monitor with correct 16:9 scaling
- Keyboard movement and firing
- Audio capture after a user gesture
- Restart behavior after game over
- Console Show Stats application/system CPU, memory, GPU, and VRAM

Kiro MUST keep telemetry sources distinct. Console **Show Stats** is the application and system resource overlay. CloudWatch provides service metrics such as frame capture rate and round-trip time. Client FPS, dropped frames, packet loss, and jitter require WebRTC or Web SDK client statistics and MUST NOT be attributed to the console resource overlay.

Kiro MUST compare every configured location test with the browser preview before declaring deployment complete. It MUST investigate evidence from status reasons, application logs when configured, Show Stats, and read-only CloudWatch metrics before changing the package.

### Resource Safety

- Kiro MUST label each bucket, application, stream group, and stack as `existing` or `created-for-this-deployment` in `DEPLOYMENT.md`.
- Kiro MUST establish resource ownership before changing stream-group class, capacity, locations, or other shared settings. It MUST leave existing settings unchanged unless the user explicitly asks for the change and confirms the cost and availability impact.
- Kiro MUST NOT delete an existing stream group or artifact bucket as part of application deployment or cleanup.
- Kiro MUST NOT delete unrelated S3 prefixes or GameLift Streams applications.
- Kiro MUST request confirmation before revoking a stream URL, disassociating or deleting an application, removing uploaded artifacts, changing termination protection, or deleting infrastructure created for this deployment.
- Kiro SHOULD preserve the current working package and application until a replacement has passed streamed acceptance.

### Educational Explanations

When the user asks what Kiro is doing, Kiro MUST explain the mechanism rather than only report command success. Explanations SHOULD cover:

- How Vite, Phaser, Electron, S3, the GameLift Streams application, and the stream group fit together
- How Kiro decides whether to reuse or provision the bucket, application, and stream group
- Why durable bucket and stream-group resources are provisioned with infrastructure as code
- Why the browser preview is the development test and the Windows stream is the executable test
- Why the application source is an unpacked private S3 folder
- Why changing S3 objects requires a new GameLift Streams application
- How multiple stream locations improve reliability
- Which AWS CLI command corresponds to each console action

When producing architecture or process diagrams, Kiro MUST use Mermaid with this frontmatter:

```mermaid
---
config:
  theme: neutral
  look: classic
---
flowchart TB
    source["Browser game"] --> package["Windows Electron package"]
    package --> storage["Private Amazon S3 folder"]
    storage --> application["GameLift Streams application"]
    application --> group["Multi-location stream group"]
    group --> browser["Browser test stream"]
```

## Completion Standard

Kiro MUST treat deployment as complete only after the resource decisions are recorded, any requested infrastructure is active, browser checks and deterministic package validation pass, the application is `READY`, replication completes in every configured location, and streamed Windows runtime acceptance passes in every configured location. It MUST preserve the validated package and report evidence for each completed gate.
