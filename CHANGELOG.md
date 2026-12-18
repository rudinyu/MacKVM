[繁體中文](CHANGELOG.zh-TW.md)

# Changelog

## Unreleased

### Documentation

- Add VMware Fusion and Workstation mouse-setting guidance to the debugging
  guide, distinguishing the user-confirmed Fusion setting from the unverified
  Workstation suggestion.

### MacKVM 1.103.00 (build 107) — Multi-client pairing and input target control

- Allow up to four unpaired pairing requests at once, with at most two per
  source and five admission slots total; reserve one slot for an already-paired
  peer.
- Persist the server-side input target order, with client 1 as the primary
  target. Cycle through online targets with Ctrl-Option-Command-Right, select
  slots 1–9 directly, or return control to the local Mac with
  Ctrl-Option-Command-L or Escape. Keep paired clients' secure sessions warm
  and switch control targets immediately, with peer-scoped input and session
  fencing. Existing K/O shortcuts keep their behavior.

### MacKVM 1.102.09 (build 106) — Pairing admission, recovery, and shutdown fixes

- Restrict automatic Local Network recovery checks to paired peers, so an
  unpaired peer's reachability cannot clear the blocked state. Keep explicit
  manual checks available for unpaired peers. Add regression coverage for
  paired-peer selection and unpaired reachability.
- Count inbound pairing as in flight only after a signed request is verified;
  add regression coverage for verified request tracking and cleanup.
- Limit unauthenticated connections per source and close connections that do
  not complete the handshake before their timeout. Add regression tests for
  per-source admission limits and timeout cleanup.
- Wait for discovery and secure-session cleanup before continuing app shutdown,
  with a bounded timeout. Add regression coverage for service cleanup and the
  shutdown completion barrier.

### WindowsKVM 1.03.01 (build 115) — Version metadata rebuild

- Rebuild alongside the MacKVM 1.102.09 update with updated WindowsKVM version
  metadata only; this release contains no Windows behavior changes.

### MacKVM 1.102.08 (build 105) — Pairing consent attempt binding

- Bind each incoming Accept/Decline prompt to a fresh local attempt ID instead
  of relying on the sender-selected wire request UUID. Before responding, the
  service verifies the current attempt, peer ID/public key, and displayed
  verification code, then consumes the decision once.
- Fence deferred send callbacks and UI cleanup to the exact connection and
  attempt so stale actions cannot affect a retry that reuses a wire ID.
- Add regression coverage for same-peer/same-key/same-code request-ID reuse and
  a replacement with a different key. Physical two-Mac pairing acceptance
  remains pending.

### MacKVM 1.102.07 (build 104) — Local Network recovery and lifecycle fixes

- Recover secure Bonjour services independently after Local Network denial,
  with exponential retries from 4 to 60 seconds and immediate backoff resets
  after path, app-activity, manual-check, or service-ready changes. Ready
  browsers stay alive during automatic checks so discovered peers are retained;
  explicit manual checks can still refresh discovery.
- Add structured transport and deferred-check diagnostics to confirm whether
  bare TCP probes are being counted as active pairing; the pairing-count
  behavior remains unchanged pending logs from the affected Macs.
  Event-driven network checks use a shorter 1.5-second throttle than timer
  checks.
- Revalidate control state after input capture starts, stop a tap if permission
  revocation reenters during startup, and require both listening and
  Accessibility access before outbound capture can begin.
- Stop permission polling while a Login Item has hidden its window and resume
  it when the window is visible. Add a six-second watchdog to guarantee app
  termination completes if a shutdown callback stalls.
- Add regression tests for retry backoff/reset, automatic discovery retention,
  event-driven throttling, permission revocation during capture, and bounded
  termination. These macOS-only changes do not modify WindowsKVM or the shared
  wire format. Physical permission-transition and two-Mac acceptance remain
  pending.

### MacKVM 1.102.06 (build 103) — UI lifecycle subscription fix

- Observe connection and application focus notifications once in the shared
  bootstrap instead of recreating those subscriptions in each view.
- Ignore repeated peer states and completed permission-prompt events before
  publishing UI state. Preserve the automatic network-check interval.
- Add regression coverage and manual acceptance steps for Connection/Settings
  hangs. The reported hangs have not yet been reproduced or confirmed fixed
  on the affected M5 and Intel Macs.

### MacKVM 1.102.05 (build 102) — path denial recovery and durable diagnostics

- Include connection-probe Local Network denial in the shared blocked state.
  While a peer is available and pairing is idle, re-probe a blocked path every
  four seconds; a successful probe clears the corresponding transport/probe
  sources and retries the selected pending secure connection. Unknown or
  missing-peer results do not count as recovery.
- Move permission snapshots and startup signing diagnostics to notice-level
  logging, and split public signing metadata into short messages with the
  comparison summary first. Info-level messages normally remain in memory;
  notice-level retention is still subject to the system's storage limits.
- A controller and its session hotkey tap use listening access plus
  Accessibility without requiring local event-posting preflight. A receiver
  with trusted Accessibility but a negative posting preflight must pass a
  bounded functional loopback check before receiving control; an unsuccessful
  check denies input. The healthy posting path skips the check.
- Hide the Local Network prompt acknowledgement and Settings action after a
  successful network test or a current authenticated connection, without
  persisting a global permission grant. Existing installations show neutral
  Settings/check actions while unverified, instead of repeating the first-run
  prompt acknowledgement after an upgrade.
- Connection-level **Local network prohibited** has been observed in the
  supplied logs; DNS-SD PolicyDenied has not. Real-device recovery, loopback
  behavior, pairing, and input acceptance remain pending.

### MacKVM 1.102.04 (build 101) — Local Network guidance and signing diagnostics

- Show the combined discovery/session Local Network denial in the nearby-device
  empty state and pairing guidance, with a link to Settings. Distinguish an
  explicit pairing transport denial from a generic firewall/network wait.
- Separate binary hash changes from Team ID, designated requirement, and leaf
  certificate comparisons. Include public signing metadata and per-field
  comparisons in startup logs and copied support information; legacy records
  without the added fields remain unknown, and ad-hoc signing is labelled.
- Retain build-aware review invalidation and component-specific automatic
  recovery while access is blocked. Automated policy tests do not establish
  that the reported two-Mac pairing failure is fixed; physical acceptance remains
  pending. Connection-level Local network prohibited was observed; DNS-SD
  PolicyDenied was not observed.

### MacKVM 1.102.03 (build 100) — live permission status and Local Network retry

- Refresh the system-reported keyboard listening, posting, and Accessibility
  checks every two seconds while an app surface is visible, including when it
  is inactive, and stop refreshing when all surfaces close. Show when the
  checks were last refreshed; manual and foreground/settings-return refreshes
  are coalesced, and diagnostic logging is deduplicated.
- Derive Local Network status from current evidence: a current authenticated
  connection reports working, an exact macOS local-network denial reports
  blocked, and other results remain unverified. An explicit check probes a
  known peer for up to seven seconds and shows the result time; a timeout
  remains unconfirmed. With no known peer, refresh Bonjour discovery while
  idle for two seconds and report when no peer is found.
- These checks report current system signals and connection evidence; they do
  not confirm a separate permission grant or guarantee that macOS will retain
  an existing privacy grant after an upgrade.
- Physical permission, input, and remote-control acceptance on macOS 27.0.1
  and 26.7.1 remains pending.

### MacKVM 1.102.02 (build 99) — privacy access checks and upgrade identity

- Report the CoreGraphics keyboard-event listening and posting checks and
  Accessibility trust separately. Capture follows the listening check;
  injection requires Accessibility trust and the posting check. IOHID results
  remain tri-state diagnostics, and “System reports access” does not claim a
  separate permission grant.
- On macOS 27, point to Device Control and Data Access for keyboard-event
  access. The Local Network checklist distinguishes review from verification,
  and a reported macOS denial exposes a link to its settings.
- Refuse to replace an installed Team-identified app when the incoming app has
  a different Team ID or designated code-signing requirement. Installation
  does not reset privacy permissions and leaves pairing keys intact; macOS
  decides whether existing grants apply to the incoming app.
- Before quitting during an app-owned control session, return display and input
  to the original controller according to the session role; leave idle and
  manually owned display routes unchanged.
- Physical input and remote-control acceptance on macOS 27.0.1 and 26.7.1
  remains pending.

### MacKVM 1.102.01 (build 98) — connection diagnostics and DMG recovery

- Restore the app-only DMG with Finder install/uninstall commands and bilingual
  guides; keep the installer-package layout opt-in.
- Show a localized Local Network settings diagnostic when Network.framework
  reports that macOS denied local-network access.
- Permit the reciprocal secure connection only when the selected peer's
  deterministic outbound attempt reports that exact denial. Existing verified
  handshake, UUID-role, and pinned-key checks still gate admission.
- Physical two-Mac pairing and connection acceptance remains pending; this
  change does not establish that the reported pairing failure is fixed.

### MacKVM 1.102.00 (build 97) — clipboard sync and control HUD

- Add negotiated, opt-in plain-text clipboard synchronization with WindowsKVM.
  Both paired devices must enable it, and sync runs only after control is
  granted. Starting a session establishes a clipboard baseline without sending
  existing contents; legacy peers that omit the capability receive no
  clipboard traffic.
- Limit synchronization to UTF-8 plain text up to 32 KiB and skip macOS items
  marked concealed, transient, or auto-generated. Clipboard contents are not
  written to logs or support diagnostics.
- Show a brief non-activating macOS HUD after keyboard ownership actually
  changes.

### WindowsKVM 1.03.00 (build 114) — clipboard sync and control status

- Add per-peer, off-by-default consent for negotiated plain-text clipboard
  synchronization, with baseline sampling, bounded payloads, and fail-closed
  handling of recognized clipboard policy markers.
- Show a brief non-activating prompt after a successful control grant or
  confirmed local return. Physical Windows and HiDPI acceptance remains
  pending.

### MacKVM 1.101.01 (build 96) — Packaging and permission updates

#### Signed installer distribution

- Replace Finder-double-click shell files with a Developer ID Installer-signed
  `MacKVM.pkg` and bilingual installation guides in the release DMG. The DMG
  contains the package rather than a duplicate loose app bundle.
- Submit, staple, and verify the standalone package before embedding it in the
  separately signed and notarized DMG; keep independent checksums and submission
  metadata for both artifacts.
- Document manual Finder-based uninstall steps in English and Traditional
  Chinese. Keep `scripts/uninstall-app.sh` as a repository/CLI advanced tool;
  do not ship it as a Finder-executable command.
- Add mocked release checks for Installer identity signing, package signature
  and ticket verification, notarization order, and a DMG layout without
  `.command` files.

#### Input Monitoring permission recovery

- After a Request Input Monitoring action, open the matching Privacy & Security
  pane when access remains ungranted; skip the fallback when permission is
  granted or another permission is requested.
- Add focused policy tests for the fallback decision.
- Localize the setup, permission, and control-status text in English and
  Traditional Chinese to avoid mixed-language UI in those sections.

### WindowsKVM 1.02.32 (build 113) — RC3 testing channel

- Shorten the Advanced control-notification status to “Available” and the
  Physical input path option to “Remote input to this PC”. These are display
  labels only; selection and remote-input behavior are unchanged.
- Physical Windows and HiDPI visual acceptance of the updated labels is still
  pending.

### MacKVM 1.101.00 (build 95) — complete removal tooling

- Add an explicit per-user purge mode with a no-change preview and destructive
  confirmation. Remove saved trust, the exact identity Keychain item and
  preferences, and reset only MacKVM's resettable TCC permissions.
- Keep app-only removal as the default. Report failures and the manual Local
  Network, Login Items, Notifications and third-party firewall cleanup steps;
  optional Apple firewall cleanup targets only the installed app path.
- Remove only the app's exact cache and saved-window-state directories. Refuse
  unsafe paths and a running app; retain identity metadata if key deletion
  fails, and retain the app if explicitly requested firewall cleanup fails.
- Add 17 isolated uninstaller regression cases to local CI. System permission
  and Keychain calls are mocked; real cleanup requires user-run acceptance.
- Synchronize the English and Traditional Chinese documentation. No new DMG
  is published by this source update; the existing build 94 DMG still contains
  the app-only uninstaller.

### MacKVM 1.100.12 (build 94)

- Permit a local display-return attempt through a matching, previously verified
  native selector when the inactive monitor disappears from discovery. Cached
  metadata does not authorize a new remote route or prove physical presence.
- Carry manual display-route ownership to the receiving peer so K changes input
  only on both ends. O explicitly restores display and input after a K session.
  Missing request fields preserve legacy automatic-routing behavior.
- Validate the selected peer key, pairing admission, and commitment before
  resolving simultaneous pairing requests; an invalid request cannot cancel
  the user's active outbound pairing. A colliding incoming request stays
  provisional until local Accept, so replayed signed messages cannot retire
  the selected outgoing request by themselves.
- Report failed durable trust removal instead of claiming Forget succeeded,
  keep the peer revoked for the current run, and offer a persistence retry.

### WindowsKVM 1.02.31 (build 112)

- Deliver validated printable characters as Unicode, and resolve shortcut
  keys against the target keyboard layout while preserving modifiers and the
  held-key mapping across repeats and key-up. IME and Raw Input applications
  still need native Windows acceptance testing.
- Answer mDNS address questions for the advertised hostname, with exact owned
  names and bounded question parsing instead of a service-name substring.
- Derive Simple and Advanced readiness from the same runtime state, including
  Local-only mode and unavailable listeners.
- Recreate the resident tray icon after Explorer recreates the taskbar without
  restarting listeners or clearing paired-device trust.
- Accept and validate the optional display-route ownership request field used
  by the updated macOS client without changing the receiver-only role.

## 1.100.11 (build 93) — 2026-10-02

### Fixed

- Release the persistent display-idle assertion when the selected display is
  absent and its route is not confirmed remote. Keep the saved EDID metadata
  and native return route available without treating their cache as presence.
- Bind confirmed routes to the selected display and input configuration so an
  old switch completion cannot re-enable a lease for a changed configuration.

### Known limitation

- A monitor showing the other device may disappear from CoreGraphics just as
  an unplugged monitor does. A confirmed remote route still keeps the lease;
  remote-route unplug and manual OSD changes need physical acceptance and are
  not claimed as reliably detected. Disable automatic DDC/CI or quit to
  release the assertion in that case.

## WindowsKVM 1.02.30 (build 111) — 2026-10-02

### Fixed

- Return both pairing admission slots exactly once after setup failures,
  consent-task faults, cancellation callback errors, or connection teardown.
- Drain the accept loop and active pairing handlers before disposing listener
  resources, including when shutdown and disposal happen concurrently.

## 1.100.10 (build 92) — 2026-10-02

### Fixed

- If DDC readback cannot confirm an input change, send a compensating command
  for the saved local input and retain the verified display selector for
  recovery. The keyboard hand-off remains blocked until the remote route is
  confirmed.

## WindowsKVM 1.02.29 (build 110) — 2026-10-02

### Fixed

- Fence in-flight pairing commits against Forget so a delayed signed pairing
  completion cannot restore the removed trust pin or control approval.
- Fail closed when the Local-only preference cannot be read; report write
  failures and disable remote input for the current run.
- Track held media keys so session teardown can send their key-up events.
- Report Pairing and Secure Connect listener failures independently.

## 1.100.10 (build 91) — 2026-10-02

### Fixed

- Route ordinary keyboard/mouse control requests through the display-first
  flow whenever automatic DDC/CI switching is enabled. A failed display
  switch now leaves input local instead of transferring control to a Mac
  whose monitor is still showing the other computer.
- Verify VCP 0x60 readback after writing a monitor input selection before
  reporting the route as switched. Retry the readback for a bounded interval
  to allow the monitor to apply its input mux.

## WindowsKVM 1.02.28 (build 109) — 2026-10-02

### Fixed

- Report listener, Secure Connect, and remote-input admission states truthfully
  in Advanced setup instead of showing static macOS permission checks as green.
- Persist the Local Windows input only preference across restarts and include
  a bounded, code-redacted status log in copied support information.
- Clarify that the Windows device list contains trusted Macs and that pairing
  is initiated from the MacKVM side.

## 1.100.10 (build 90) — 2026-09-16

### Fixed

- Keep the verified external display path awake while automatic DDC/CI
  switching is enabled. This prevents Intel framebuffer/I2C providers from
  going idle between switches, matching the reliability of `caffeinate -d`
  without requiring a separate process. Disabling automatic switching or
  quitting MacKVM releases the assertion and restores normal display sleep.
- Show the display-path keep-awake behavior next to the automatic switching
  toggle so the power-policy change is explicit.

## 1.100.10 (build 89) — 2026-09-16

### Fixed

- Resolve Intel `IOFramebuffer` instances through CoreGraphics'
  `CGDisplayIOServicePort` mapping before using metadata fallback. This avoids
  confusing the IOKit path suffix (for example `@1`) with
  `CGDisplayUnitNumber` (for example `7`), which could make a valid MA270U
  disappear from native DDC discovery.
- Require an identity-only fallback to be unique before exposing it for DDC,
  preserving the fail-closed behavior for cloned zero-serial displays.

## 1.100.10 (build 88) — 2026-09-15

### Fixed

- Keep every native DDC route awake for the duration of its read/write, which
  mirrors the short `caffeinate -d` workaround observed on Intel Macs without
  changing the user's persistent display-sleep policy.
- Recover vendor/product IDs from the canonical native display selector when
  CoreGraphics temporarily has no live display entry, so model-specific input
  mappings such as the BenQ MA270U USB-C value (19) are still used.

### Diagnostics

- Add structured DDC logs for the selector, resolved mapping source, VCP value,
  display wake, and bounded power assertion lifecycle.

## 1.100.10 (build 87) — 2026-09-15

### Stable macOS release

- Refresh the macOS build metadata from build 86 to build 87 while preserving
  the existing 1.100.10 release behavior and documentation.
- Publish the universal macOS DMG as a stable release without an RC label.

### Windows RC2.1 companion build

- Package the merged cross-platform tree together with WindowsKVM 1.02.27
  build 108 for the Windows RC2.1 validation release.

## 1.100.10 (build 86) — 2026-09-15

### Fixed

- Rebuild release app slices from clean architecture-specific SwiftPM output so
  packaged executables cannot retain stale `Mac` labels after the source has
  been changed to platform-neutral `device` labels.
- Wake the local macOS display pipeline with native user activity immediately
  before an incoming KVM display route is switched.

### Changed

- Use platform-neutral remote-target labels such as **Show other device** and
  **Other device** throughout the app, status messages, and user guides so
  Windows peers are represented correctly and future Linux peers do not appear
  to be Macs.

## 1.100.09 (build 84) — 2026-09-15

### Fixed

- Clear the stale pairing status immediately after a device is forgotten, so
  the menu bar no longer continues to show the forgotten Windows KVM after
  the pairing is removed.
- Reject a late pairing-completion status after the peer's trust generation or
  signing key has changed, so a concurrent Forget action remains authoritative.
- Use platform-neutral **Nearby devices** and **Unavailable paired devices**
  labels so Windows peers are represented correctly and future Linux peers do
  not appear as Macs.
- Verify both slices separately when building the universal DDC diagnostic so
  the release validation works with the current Xcode `lipo` command syntax.

## 1.100.07 (build 82) — 2026-09-14

## 1.100.06 (build 81) — 2026-09-13

### Added

- Include double-click install and uninstall commands plus the installation
  guides in the DMG. The scripts validate the MacKVM bundle and preserve
  pairing data, private keys, preferences, and macOS privacy permissions.

### Fixed

- Preserve fractional trackpad scrolling and terminate active scroll and
  momentum phases during teardown; release held media keys and preserve
  keyboard auto-repeat state.
- Use the correct Carbon no-dead-key option and keep manual
  `Control-Option-Command-K` sessions from restoring the display route after
  transport loss.
- Add an authenticated application heartbeat lease so a peer that sleeps or
  stops servicing MacKVM is cleared even when its TCP socket remains open;
  both Macs must use the current secure-session capability.

## 1.100.05 (build 80) — 2026-09-07

### Fixed

- Give pairing's Accept and Confirm steps a separate bounded user-decision
  timeout, while retaining shorter deadlines for the pre-authentication
  transport phases.
- Ignore duplicate reveal and confirmation frames after a contribution has
  already been recorded, preventing an unpaired request from extending its
  slot indefinitely.

## 1.100.04 (build 79) — 2026-09-04

### Added

- Add a separate Developer ID release script that signs the app and DMG,
  submits the DMG to Apple's notary service, staples the accepted ticket, and
  regenerates the final checksum without storing credentials in the repository.

### Changed

- Require a secure timestamp whenever a Developer ID signing identity is used,
  while keeping the default local packaging path ad-hoc signed.

## 1.100.03 (build 78) — 2026-09-04

### Fixed

- Detect authenticated secure-session loss even when the peer has no local
  keyboard or mouse, using bounded TCP keepalive and transport-viability
  handling. Stale sessions are cleared so the selected peer can reconnect
  without a manual **Disconnect** action.

## 1.100.02 (build 77) — 2026-08-31

### Fixed

- Ending a `Control-Option-Command-K` session — by K, Escape, or the peer's
  return action — no longer fires a DDC switch. The manual-monitor session is
  now tracked as not owning the display route, so only the plain and combined
  (`Control-Option-Command-O`) routes restore the local display when control
  ends, matching the documented K contract of moving input only.
- Extend the manual acceptance path to test the controller-side second
  `Control-Option-Command-O` press when only the shared keyboard is attached,
  while documenting that the receiver-side hotkey test requires a physical
  keyboard on the receiver.

## 1.100.01 (build 76) — 2026-08-26

This patch release hardens cross-Mac input and secure-session teardown after
the 1.100.00 release.

### Fixed

- Keep horizontal and vertical scroll deltas consistent with the single unit
  carried by the remote-input protocol, including tilt-wheel events.
- Clamp reported pointer pressure instead of dropping events that could leave
  a remote button state unmatched.
- Preserve reconnect intent when pairing completion races an in-flight
  handshake, and keep explicit disconnects from restarting a close in flight.
- Suppress automatic reconnect after an explicit disconnect even when the
  selected peer has already been cleared.

## 1.100.00 (build 75) — 2026-08-26

This release completes the local keyboard, mouse, and trackpad sharing path
for both Apple Silicon and Intel Macs, while retaining the documented external
USB wiring requirements.

### Fixed

- Forward trackpad-compatible pointer input, including clicks, secondary
  clicks, drag pressure when available, high-resolution two-axis scrolling,
  scroll phase, momentum, and line/pixel units.
- Allow either Mac to originate local keyboard, mouse, and trackpad control;
  the physical USB switch topology remains separately validated when external
  devices must be shared.
- Keep sleep/wake teardown and explicit disconnect handling from leaving the
  peer session or Hotkey path stuck.

## 1.00.00 (build 74) — 2026-08-24

This is the first formal MacKVM release. It includes the complete secure
pairing, native cross-architecture DDC/CI, keyboard/mouse hand-off, recovery,
and permission-aware control workflow delivered through the 0.12.x series.

### Fixed

- Keep `Control-Option-Command-K` as the keyboard/mouse control toggle for a
  monitor input selected manually. It no longer starts the display-first DDC
  route; `Control-Option-Command-O` remains the automatic display-plus-input
  hand-off shortcut.
- Close the secure transport before system sleep and restore the selected peer
  after wake, so the other Mac releases remote input and Hotkey switching does
  not remain blocked by a half-open session.

## 0.12.31 (build 71) — 2026-08-24

This release collects the reliability, display-routing, and control-flow fixes
made since the v0.12.4 release, and makes the pairing workflow easier to
understand during an active request.

### Pairing and control

- Keep pairing progress, an incoming **Accept** request, and the initiator's
  **Confirm code** action in one top-level menu section. The confirmation is no
  longer separated below unrelated monitor and peer sections, so the two-step
  pairing flow is visible while it is waiting for the next action.
- Harden pairing completion and timeout handling, including request/peer/
  generation matching and persistence before a session is considered paired.
- Make the `Control-Option-Command-O` display-first shortcut use the same
  protected hand-off and local-return behavior as **Show other Mac**.
- Improve keyboard/mouse return paths, emergency hotkeys, input release after
  event-creation failures, and control-request feedback.

### Reliability and display support

- Add bounded network-service recovery with readiness-aware backoff reset and
  preserve the selected display route across hot-plug refreshes.
- Keep onboarding state synchronized between the menu-bar scene and the main
  window, and distinguish launch-at-login approval from an enabled state.
- Validate modifier flags, prevent duplicate admission releases, and reject
  invalid peer arbitration inputs.
- Continue using native DDC/CI on Apple Silicon (`IOAVService`) and Intel
  (`IOI2C`), with cross-architecture diagnostics and safer display selection.

### Documentation and verification

- Synchronize the app version, build number, DMG checksum filenames, roadmap,
  and English/Traditional Chinese HTML and Markdown documentation.
- Local CI passed all 268 tests and built both arm64 and x86_64 app bundles.
