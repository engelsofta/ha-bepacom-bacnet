# Changelog

## 1.6.6 - 2026-12-02

**BACnet lost its brackets. It got over it.**

### Home Assistant Core 2026.12 compatibility

- Fix three `DeviceInfo` deprecation warnings introduced by the Home Assistant Core 2026.12 update. Beacon now passes the BACnet manufacturer, model, and firmware version directly to `DeviceInfo`.
- Preserve existing device identifiers and the fallback display name when BACnet device metadata is unavailable.

Restart Home Assistant after updating the integration.

## 1.6.5 - 2026-11-05

- Introduce a polished gold Beacon icon matching the Engelsoft integration family.
- Ship transparent standard, high-resolution, light and dark brand assets for Home Assistant and the Marketplace.
- Add the new artwork and a centered product header to the README.

## 1.6.4 - 2026-11-05

- Lead installation instructions with the built-in Marketplace on Home Assistant 2026.11+, including catalog search and Add from link; retain HACS guidance for older supported versions.
- Improve English Explorer translations and language-aware live dashboard date and number formatting.
- Refine the light background and align header action buttons.
- Clean up pending Protocol V2 commands on send failures, cancellation and disconnects without retrying ambiguously delivered writes.
- Preserve administrator authorization for all twelve Explorer WebSocket commands.

## 1.6.3 - 2026-11-04

- Require administrator privileges for all twelve BACnet Explorer WebSocket commands, including reads, device writes, override changes, entity removal and integration reloads.
- Reject non-admin requests before scheduling handlers or accessing BACnet devices and integration configuration.
- Add regression coverage for every registered Explorer command and administrator authorization.

## 1.6.2 - 2026-10-24

**One manifest to rule them all. The spare has left the building.**

- Remove an obsolete nested Brands submission manifest and duplicate artwork. The HACS default-store checks can now identify the integration unambiguously.
- Keep the integration's supported local brand/icon.png and brand/logo.png assets.
- Add a repository-layout regression check for exactly one integration manifest.

## 1.6.1 - 2026-10-24

**No BACstac? No panic. We brought directions.**

- Explain the BACstac prerequisite at the start of setup and link directly to its installation repository. Your gateway no longer needs to be found by interpretive dance.
- Keep automatic setup open when BACstac cannot be reached, with **Search again** and **Configure an external gateway** actions.
- Show a separate update message for an incompatible gateway. Offline and outdated now have their own name tags.
- Include German and English guidance, with regression coverage for retries, compatibility checks, and successful discovery.
- Redact API tokens and connection titles from downloaded diagnostics. Credentials have declined their invitation to the bug report.

## 1.6.0 - 2026-10-23

**V2 or not V2? That is no longer a question.**

### Compatibility change

- Require Engelsoft BACstac Protocol V2. Gateways without compatible V2 support are rejected with an update message. Update BACstac before installing this release; the legacy compatibility lane is officially closed for renovation. Permanently.

### One protocol, fewer plot twists

- Remove legacy protocol negotiation, the old `/ws` connection path, individual REST subscription creation/renewal/removal, and the unused per-point subscription scheduler. The gateway now owns its COV and polling plan without an integration-side tribute band.
- Preserve the REST endpoints still used by the current gateway for inventory, diagnostics, startup target configuration, and supported writes. A URL containing `apiv1` is not automatically a fossil.
- Keep one V2 managed WebSocket feed with reconnect handling and event-sequence checks. No secret handshake with the previous century.
- Replace repeated Protocol V2 labels with connection and processing information. The dashboard has stopped announcing its own plumbing at every opportunity.
- Keep protocol details in technical diagnostics, where they can discuss version numbers in peace.
- Add negotiation tests for current, old, foreign, malformed, and unavailable gateways. An offline gateway remains a connection error, not an unexpected history lesson.
- Rebuild the frontend with cache build `0722`.

## 1.5.8 - 2026-10-22

**Headers need boundaries. And apparently, a solid background.**

- Give the sticky Inspector header an opaque base beneath its glass finish. Form fields can no longer audition as subtitles behind the buttons.
- Fix the light-theme background composition. A translucent color tried to join a list of background images; CSS declined the invitation.
- Consolidate Inspector header and action styles, removing conflicting legacy, mobile, and light-mode rules. Fewer cooks, fewer mysterious casseroles.
- Add a Chromium regression test using the actual production components. It checks sticky headers, opaque surfaces, foreground hit testing, and one-row Inspector actions in light and dark mode at desktop and phone widths. The desktop table header gets its own scrolling check; mobile keeps its cards.
- Document how to run the browser test with an existing Playwright installation. No gateway required; the test building runs on demo data and optimism.
- Rebuild the production frontend with cache build `0721`. Same controls, less accidental X-ray vision.

## 1.5.7 - 2026-10-20

**No ghosts in the header. Just a gateway with a blush.**

- Make the sticky table header fully opaque in light and dark mode. Scrolling rows have been politely asked to stop photobombing the column titles.
- Match Beacon's main heading to CoverControl's font family, weight, and responsive 28–38 px sizing. The siblings finally agreed on a dress code.
- Give the bottom BACstac add-on button a subtle red tint, with matching hover and light-theme colors. The gateway is blushing, not reporting a fire.
- Rebuild the production frontend and advance the cache identifier to `0719`. Fresh paint deserves a fresh browser invitation.

## 1.5.6 - 2026-10-20

**Click responsibly. BACnet is watching.**

- Give the table header Inspector-style tabs, a highlighted sort column, and a sticky seat above scrolling rows. The headings have finally learned to stay put.
- Line up status labels, numbers, and supporting details. The metrics have stopped playing musical chairs.
- Retire the Diagnostics version footer. App and Protocol have left the chat (and the extra divider).
- Hide the Device filter when there is only one device. A one-item guest list does not need a bouncer.
- Shorten filter labels and dress supported dropdown menus in matching rounded surfaces, warm accents, and selection checkmarks. Native menus remain the fallback on other browsers.
- Give Inspector and virtual-entity source boxes matching glass cards. Fit Save, Discard, and Reset into one civilized row.
- Open Home Assistant dialogs only from entity-name links. Values, icons, and spare table space now select the point for the Inspector instead of launching surprise parties.
- Double-click the search field to clear it immediately. Your typo now has an emergency exit.
- Simplify the header by removing its extra brand mark and build label.
- Rebuild the production frontend with cache build `0716`.

## 1.5.5 - 2026-10-20

**⚡ Go with the BACflow.**

- Bring motion back to Diagnostics with staggered golden packets traveling through the processing pipeline. Your data has a tiny express lane again.
- Turn the animation vertically on smaller screens, pause it when disconnected, and respect reduced-motion preferences. Decorative packets illustrate direction; they are not individual network events wearing gold jackets.
- Give protocol health a clearer layout with larger figures, fine separators, and a dedicated command-response-time metric. No magnifying glass required.
- Move gateway version details into a tidy footer and adapt the metrics layout for tablets and phones.
- Remove the dark background blocks behind table checkboxes and object IDs, including mobile object cells. The glass table has evicted its two awkward roommates.
- Preserve fixed table columns and rebuild the production frontend with cache build `0705`.

## 1.5.4 - 2026-10-20

**☀️ I can see clearly now, the haze is gone.**

- Give Light Mode darker anthracite text and stronger secondary labels. Reading BACnet points should not require detective equipment.
- Make cards more opaque with neutral off-white surfaces, softer shadows, and subtle gray borders. The dashboard has returned its milk mustache.
- Replace beige table group bands with quiet neutral rows and fine separators. The spreadsheet has officially left the custard factory.
- Reduce the pale background overlay so the RoomControl artwork can breathe again.
- Reserve gold for selected controls, focus, and restrained accents; give ordinary headings a neutral voice.
- Apply shared light-theme tokens across the toolbar, cards, Live View, and Diagnostics while keeping the dark-theme styling intact.
- Rebuild the production frontend with cache build `0703`.

## 1.5.3 - 2026-10-20

**🥃 Stay glassy, BACnet.**

- Borrow EnergyFlow's original smoky-glass card styling: warm local highlights, fine borders, layered shadows, and matching blur. Beacon finally got invited to the family furniture catalog.
- Use shared card tokens across the status strip, Explorer, Inspector, Live View, Diagnostics, virtual-entity cards, and mobile point cards. Everyone got the same dress code.
- Fix the filter toolbar's separate styling so it actually receives the same glass treatment. It can stop pretending to be a transparent sandwich bag now.
- Carry EnergyFlow's matching light appearance into the shared card settings. Sunglasses remain optional.
- Keep cards directly on the background and retain the quieter typography and static diagnostic indicators from 1.5.2.
- Rebuild the production frontend with cache build `0702`.

## 1.5.2 - 2026-10-19

**🛋️ Less glass, more class.**

- Remove the giant glass pane behind the workspace. Cards now sit directly on the RoomControl background, just like their Engelsoft siblings. The dashboard has moved out of its display cabinet.
- Extend the Explorer's calm styling to Live View and Diagnostics: neutral surfaces, lighter typography, quieter chart bars, and plain source labels. The interface has officially switched to indoor voices.
- Retire pulsing indicators, glowing dots, traveling particles, and colorful diagnostic gradients. Actual errors still get to raise their hand.
- Give selection checkboxes their own compact sizing instead of treating them like text fields, addressing the tiny white visual hitchhikers.
- Keep the open-card layout consistent in light mode, dark mode, and mobile views.
- Bring the README back to the present: document automatic/manual setup, API tokens, MSO representations, managed polling, pending changes, and export limits. Remove the imaginary global-options menu. No treasure map required.
- Rebuild the production frontend with cache build `0701`.

## 1.5.1 - 2026-10-19

**🧘 Keep calm and BACnet on.**

- Remove the green tint from dark/light surfaces. The table has retired from its brief career as a cucumber.
- Replace individual metric cards with one quiet status strip and fine separators. Fewer boxes, same useful numbers.
- Give object IDs neutral colors, lighten table typography and keep gold for meaningful accents.
- Shrink runtime dots, remove glow rings and make normal direct-write markers neutral while retaining transport colors, GLT distinction and tooltips.
- De-emphasize Standard/Override labels and remove colored group bars. The dashboard has switched to decaf.
- Keep zero connection failures neutral; actual failures still stand out.
- Move area titles beside Engelsoft Beacon with RoomControl's fine gold separator; remove duplicate Live View/Diagnostics headings.
- Add breathing room below Point Inspector tabs and reduce section headings to 16 px.
- Preserve search, runtime updates, mobile gestures, settings and the RoomControl backgrounds.
- Rebuild the production frontend with cache build `0698` and validate six demo browser layouts.

## 1.5.0 - 2026-10-19

**🕶️ BACnet got a glow-up.**

- Give Beacon the RoomControl/CoverControl family look: calm glass surfaces, warm accents, consistent typography and controls. Same points, better outfit.
- Adopt RoomControl's living-room background and matching dark shading, plus its light background treatment. The sofa remains strictly read-only.
- Move desktop navigation into a compact 48 px icon rail; keep a horizontal menu on smaller screens, with labels and keyboard focus intact.
- Keep mobile search in sight and tuck extra filters into an expandable panel with an active-filter count. Less scrolling through furniture, more finding sensors.
- Remove the mobile HA menu button while retaining the swipe from the left edge.
- Stack Point Inspector headings and actions so long BACnet names can breathe.
- Centralize design tokens and extract structural styles from the main view implementation.
- Preserve incremental updates, stable table rows, search behavior and active-input protection from 1.4.3.
- Validate six demo browser layouts from 320 to 1440 px; rebuild the bundled frontend with cache build `0694`.

## 1.4.3 - 2026-10-19

**🚀 Less BAClog. More BACnet.**

- Search now uses lightweight cached documents and only prepares full editor payloads for displayed matches. No moving van required to find one sensor.
- Ignore stale search replies, bind toolbar actions once, shorten the typing delay and filter devices locally. The search box has stopped arguing with itself.
- Keep values updating during mouseover: your cursor is a pointer, not a time machine.
- Send changed runtime data after the initial comparison, reuse unchanged table rows and protect active inputs until focus leaves the field.
- Track transport errors, counters and independent HA feedback changes even when a BACnet value is taking a nap.
- Collect feedback candidates once per device for each batch and reuse the HA entity-registry index. Fewer sightseeing tours, more useful work.
- Simplify documentation to English and remove obsolete migration notices.
- Add search, delta, feedback and registry regression coverage; run frontend regressions in GitHub Actions.
- Refresh the bundled frontend; cache build `0691`.

## 1.4.2 - 2026-10-05

**Home is where the host isn't hardcoded.**

- added a BACstac app shortcut to the Explorer's primary navigation
- discover the registered BACstac panel dynamically, with the known installation slug as a safe fallback
- use a same-origin relative path so the shortcut works without a fixed IP address or port, including HTTPS and remote Home Assistant URLs
- preserve unsaved-change protection when leaving the Explorer for the BACstac interface
- expanded the responsive navigation to four columns and refreshed the frontend cache build to `0689`

## 1.4.1 - 2026-10-02

**Reconnect and it feels so good.**

- fixed a Protocol V2 reconnect deadlock when restoring managed gateway targets
- keep the WebSocket reader active while the reconnect callback waits for its protocol confirmation
- cancel and await unfinished restore work when the WebSocket connection closes
- added a regression test covering reconnect restoration and result processing on the same socket

## 1.4.0 - 2026-10-02

**New identity. Same BACnet. No existential crisis.**

- fixed repeated startup warnings when a saved entity ID belongs to an earlier number, switch, light, or outlet representation
- automatically remove incompatible saved entity IDs while preserving current entities, custom names, and other point settings
- complete startup cleanup before enabling automatic reloads on option changes
- added resilient BACstac startup retries and delayed repair creation for normal add-on startup races
- added Multi-State Output representations for Home Assistant lights and outlets
- added optional Multi-State Input feedback sources and suppression of consumed feedback entities
- improved the BACnet Explorer layout and Home Assistant narrow-screen integration
- restored and expanded the repository test suite
- refreshed the production frontend bundle and bumped its cache build to `0688`

## 1.3.3 - 2026-08-28 (Pre-release)

### **Less legacy, more telemetry.**

- removed obsolete constants, compatibility fallbacks, dead coordinator helpers, and remaining legacy branding
- extracted Explorer filtering, write-value parsing, transport normalization, and virtual-rule matching into focused modules
- enabled TypeScript checking for the complete Explorer implementation
- added focused tests for the extracted panel helpers
- refreshed the production frontend bundle and bumped its cache build to `0681`

## 1.3.2 - 2026-08-28

- fixed missing gateway `writable` metadata being interpreted as an explicit write denial
- infer write support for standard BACnet output objects and value objects supported by the gateway API
- preserve an explicitly reported `writable: false` as a write restriction
- accept boolean, string, and property-list writable metadata formats
- use one effective writeability decision in the Explorer, entities, and diagnostics
- expose the raw gateway decision as `writable_reported` for troubleshooting
- bumped the Explorer frontend cache build to `0680`

## 1.3.1 - 2026-08-27

### **The old name has left the building (mostly)**

- replaced remaining user-facing Bepacom branding with Engelsoft Beacon BACnet/IP and Engelsoft BACstac
- updated setup choices, repair messages, integration startup logs, Explorer messages, and the bundled brand manifest
- kept the internal `bepacom` domain, service names, entity IDs, API paths, and storage keys unchanged for backwards compatibility — because renaming the plumbing just to repaint the door is how leaks happen

## 1.3.0 - 2026-08-13

- introduced Protocol V2 communication with explicit capability negotiation and gateway compatibility checks
- added authenticated BACstac API access using an optional API token
- added clear repair issues for incompatible gateways and unavailable BACstac applications
- expanded WebSocket lifecycle management, reconnect behavior, diagnostics, command metrics, sequence tracking, and resynchronization reporting
- improved setup validation, error handling, connection diagnostics, and runtime transport visibility
- extended Explorer Protocol V2 health, live activity, Point Inspector, and transport-state details
- made frontend builds reproducible and safe when custom elements are reloaded
- added automatic German/English BACnet Explorer localization based on the active Home Assistant user language
- English is now used as the fallback for unknown or missing locales
- localized live status cards, Point Inspector, diagnostics, dialogs, filters, and dynamic BACnet transport states
- added locale-aware English and German number formatting
- added a complete German README and language links between both documentation versions
- fixed frontend localization across delayed Lit renders and live partial updates without persistent DOM observers
- bumped the Explorer frontend cache build to `0679`

## 1.2.6 - 2026-08-05

### No reloads, no noise — just BACnet in sync

- Promoted integration-controlled Push/COV, Polling and Disabled modes to the stable release channel.
- Added the batched **Stac Update** action, which applies all pending transport changes to BACstac without reloading the Home Assistant integration.
- Added managed-target synchronization so BACstac can diff the desired profile and change only affected BACnet tasks.
- Reworked Diagnostics into a focused, animated processing pipeline with clearer visual hierarchy and responsive layouts.
- Simplified the persistent status area and combined Push and Polling activity into one **Updates** card with blue and green transport indicators.
- Improved Live View sizing, friendly-name resolution and navigation to the matching Point Inspector entry.
- Added automatic light and dark presentation aligned with the active Home Assistant theme.
- Improved Explorer scrolling, selection stability, dropdown styling, icons, typography and responsive use of wide screens.
- Replaced red decrease flashes with neutral violet so normal falling values no longer resemble errors.
- Reduced noisy logging and kept known network failures compact and rate-limited.
- Preserved existing internal `bepacom.*` identifiers for backwards compatibility.

**No reloads, no noise — just BACnet in sync.**

## 1.2.6 B3 - 2026-08-05

### Follow the flow, lose the noise

- Reduced the Diagnostics workspace to one focused, full-width data-processing pipeline.
- Removed duplicate configuration, runtime, efficiency, and technical-detail card groups.
- Added larger processing cards with distinct stage icons, accents, and improved visual hierarchy.
- Added a subtle animated signal travelling between processing stages.
- Added a responsive vertical flow for smaller displays.
- Automatically disables motion when the operating system requests reduced animation.
- Moved configured Push and Polling counts into the primary entity status card using blue and green indicators.
- Replaced the red decrease flash with neutral violet so normal falling values no longer resemble errors.
- Hardened new diagnostic labels and arrows against character-encoding issues.

**Follow the flow, lose the noise — BACnet diagnostics in motion.**

## 1.2.6 B2 - 2026-08-05

### Diagnostics that explain the data path

- Reworked the Diagnostics workspace into clear Configuration, Runtime Health, and Data Processing sections.
- Added a visual processing pipeline from WebSocket messages through inspected and filtered objects to effective value changes.
- Added an immediately readable filtering efficiency percentage.
- Promoted average changes per message and processing latency to operational health metrics.
- Replaced misleading active-subscription cards with the actual integration WebSocket state.
- Moved duplicate callback, payload, push, and polling counters into a compact Technical Details section.
- Preserved low-level raw counters for troubleshooting without overwhelming the primary view.
- Improved responsive layouts and matching light/dark theme presentation.

**Less number soup, more BACnet signal — diagnostics that finally speak human.**

## 1.2.6 B1 - 2026-08-05

### Integration-controlled modes, now without the reload ritual

- Added the dedicated **Apply update modes** workflow to the BACnet Explorer.
- Push/COV, polling and disabled changes are collected locally and sent to BACstac as one complete target profile.
- Applying transport changes no longer reloads the Home Assistant integration or interrupts the global WebSocket.
- BACstac can diff the desired profile and only start, stop or change affected BACnet tasks.
- The Explorer clearly marks transport modes that have been saved but not applied yet.
- The result reports the active number of COV, polling and disabled targets.
- Older add-ons without managed-target support now receive a clear compatibility message.
- Structural Home Assistant entity changes retain the separate integration reload action.
- Added regression coverage for the single-request managed-target synchronization.

**One click, zero reloads — because even BACnet deserves fewer existential crises.**

## 1.2.3 - 2026-08-04

This patch release makes transport modes immediately recognizable throughout the BACnet Explorer.

### Changed

- Added a green indicator to the **Polling** option in the Point Inspector update-mode selector.
- Standardized runtime colors across the Explorer: blue represents Push/COV and green represents Polling.
- Snapshot-based push updates now use the same blue indicator as regular Push/COV updates.
- Polling fallbacks use the same green indicator as explicitly configured Polling.

### Compatibility

- Existing config entries, transport settings, entity IDs, overrides and virtual entities are unchanged.
- No migration or reconfiguration is required.

## 1.2.2 - 2026-08-03

This stable release promotes integration-controlled BACnet transport and adds another round of Explorer usability and diagnostics improvements.

### Added

- Added robust Live View point resolution across different BACnet object notations.
- Live events now resolve their Home Assistant friendly name through device, object type and instance when the raw unique ID differs.
- Added resolved point navigation so clicking such a Live View entry still opens the correct Point Inspector.

### Changed

- Promoted per-object `cov`, `polling` and `disabled` transport synchronization from beta to the stable release channel.
- Enlarged the 60-second activity timeline and made its bars use the complete available width.
- Improved diagnostic card typography, icon sizing, spacing and responsive use of wide screens.
- Improved the contrast of BACnet object-group headings in Home Assistant light themes.

### Fixed

- Fixed Live View entries falling back to raw identifiers such as `(analog-input,[2]201)` even when a matching Home Assistant entity name exists.
- Fixed the activity timeline occupying only part of the available horizontal space on wide displays.
- Fixed overly faint Explorer group labels in light mode.

### Compatibility

- Full per-object transport control requires an Engelsoft BACstac build with `integration_controlled` support.
- Existing gateways continue to work through the legacy compatibility path.
- Existing config entries, entity IDs, overrides and virtual entities are preserved.

## 1.2.1b2 - 2026-08-03

This pre-release introduces integration-controlled BACnet transport selection and completes the light-theme polish.

### Added

- Added per-object transport synchronization from the integration to Engelsoft BACstac.
- Push points are transmitted as `cov`, polling points as `polling`, and disabled points as `disabled`.
- Added automatic restoration of the complete transport profile after WebSocket reconnects.
- Added API and coordinator tests for mixed COV, polling and disabled target profiles.

### Changed

- The integration is now the single source of truth for each entity's requested update mode when BACstac uses `integration_controlled`.
- Managed snapshot mode now listens through one global WebSocket instead of creating an additional trigger COV subscription.
- BACstac remains responsible for COV limits, throttled subscription setup and automatic polling fallbacks.
- Legacy gateways remain compatible and retain integration-side polling fallback behavior.

### Fixed

- Fixed invisible virtual-entity navigation text in Home Assistant light themes.
- Improved contrast for virtual binary-state badges such as **Plugged in**, **Unplugged** and **No light**.
- Improved light-theme icon and settings-button visibility.

### Compatibility

- Full per-object transport control requires an Engelsoft BACstac build with `integration_controlled` support.
- Existing gateways continue to work through the legacy compatibility path.
- Existing config entries, entity IDs, overrides and virtual entities are preserved.

## 1.2.1b1 - 2026-08-02

This patch release refines the BACnet Explorer introduced in version 1.2.0.

### Added

- Added an automatic light interface that follows the active Home Assistant theme.
- Added a system color-scheme fallback when Home Assistant does not expose an explicit theme mode.
- Added push-processing time and push/change efficiency to the persistent top status area.

### Changed

- Renamed the Explorer header to **Beacon BACnet** and simplified its branding area.
- Reworked the interface to match the cleaner Engelsoft NetMan dashboard language.
- Redesigned diagnostics with clearer information groups, larger values and a responsive card grid.
- Combined total points, active entities and disabled points into one compact status card.
- Reduced the height of diagnostics cards and the main navigation.
- Improved Live View tables, filters, badges, spacing and visual hierarchy.
- Removed duplicate summary metrics from Diagnostics when they are already visible in the persistent status area.
- Refined light-theme tables, forms, dropdowns, Point Inspector panels and virtual-entity views.

### Compatibility

- Existing config entries, entities, overrides and virtual entities are unchanged.
- No migration or re-pairing is required when upgrading from 1.2.0.
- The dark appearance remains the default whenever no light theme can be detected.

## 1.2.0 - 2026-07-30

This release contains all changes since version 1.1.6.

### Highlights

- Completely redesigned the BACnet Explorer with a modern Lit 3 and TypeScript frontend.
- Added global **Configuration**, **Live View**, and **Diagnostics** workspaces.
- Added a full-width live log with a 60-second activity chart, filtering, pause and clear controls.
- Added a dedicated diagnostics workspace for connection, subscription, polling and push-processing metrics.
- Added a persistent status strip for BACnet points, active entities, connection state and connection errors.

### Added

- Privacy-safe Home Assistant diagnostics downloads.
- Automated gateway API and diagnostics tests that do not require physical BACnet hardware.
- Reproducible Vite frontend builds, TypeScript checks and pinned frontend dependencies.
- Import and export of Explorer overrides.
- Reload previews showing pending entity changes.
- Immediate editor validation, entity-ID conflict detection and discard controls.
- Device, object-type, runtime, override and transport filters.
- Bulk editing for multiple BACnet points.
- Firmware and transport information in Explorer diagnostics.
- Warnings for writable points using high BACnet priorities.
- Dedicated Point Inspector, virtual entity, technical Inspector and Engineering Properties tabs.

### Changed

- Rebuilt the Explorer interface as reusable Lit components with native templates and declarative events.
- Reorganized Explorer navigation into top-level Configuration, Live View and Diagnostics sections.
- Redesigned the interface with full-width smoked-glass dashboard styling and responsive layouts.
- Moved the Point Inspector collapse control directly between the table and details panel.
- Improved table proportions, group headings, selection behavior and entity-link interaction.
- Improved native dropdown colors and readability in dark mode.
- Expanded the live log to use the available page height.
- Reduced routine log noise and moved normal write activity to debug logging.
- Known network failures now use compact throttled messages without repeated stack traces.
- Sensitive response bodies and BACnet values are no longer written to logs.

### Fixed

- Fixed table scrolling being reset while scrolling or selecting BACnet points.
- Fixed stale point-detail responses replacing a newer selection.
- Fixed live-monitor filters losing focus during refreshes.
- Fixed Live Monitor pause and clear actions while requests are in flight.
- Fixed newly created Multi-State Output switches receiving unstable `device_*` entity IDs.
- Preserved explicitly customized entity IDs during registry normalization.

### Compatibility

- Existing config entries, entity unique IDs, overrides and virtual entities are preserved.
- No configuration migration or re-pairing is required when upgrading from 1.1.6.
- The integration continues to support legacy full-snapshot WebSocket payloads.
- Managed COV targets and optimized delta updates require Engelsoft BACstac.

## 1.1.6 - 2026-07-20

This release contains all changes since version 1.1.1.

### Added

- Added managed COV target support for the optimized Engelsoft BACstac gateway while retaining legacy full-snapshot WebSocket compatibility.
- Added compact WebSocket delta processing and detailed push, subscription and processing diagnostics.
- Added a live change monitor with filtering, pause, clear, rate chart and a 10,000-entry client-side history.
- Added configurable Multi-State Output representation as either a number or switch, including configurable ON/OFF values.
- Added configurable write priorities and GLT/AS write profiles with priority release support.
- Added virtual binary entities managed by Home Assistant and wildcard search in the Explorer.
- Added `cm` as a supported length unit with automatic `distance` device class handling.

### Changed

- Redesigned the BACnet Explorer with a more compact layout, improved search controls and responsive mobile tables.
- Moved the live monitor from the Point Inspector into the runtime dashboard.
- Improved the Point Inspector layout and made its object header and action buttons sticky while scrolling.
- New installations use snapshot WebSocket transport by default; transport handling is now automatic.
- Combined push and value-change runtime statistics into a clearer overview.
- Improved startup inventory readiness checks so temporary gateway startup gaps are tolerated without dropping configured entities.
- Optimized snapshot dispatching to process configured targets instead of repeatedly walking the complete payload.
- Improved entity display names in the live monitor while retaining the Home Assistant entity ID as secondary information.

### Fixed

- Fixed unreliable behavior after repeated integration reloads by preventing duplicate subscription tasks and restoring managed targets safely.
- Fixed legacy Entity Registry overrides that renamed stable BACnet entity IDs back to `device_*` IDs after a reload.
- Fixed deferred Entity Registry override collisions when the requested ID was already occupied.
- Fixed virtual entity states not following Home Assistant updates immediately.
- Fixed the live-monitor filter losing focus during runtime refreshes.
- Fixed the live-monitor Clear and Pause buttons not updating reliably while focused or while a request was in flight.
- Fixed startup handling when one or two previously configured BACnet points are temporarily missing.
- Improved write confirmation and fallback refresh handling for commandable BACnet objects.

### Compatibility

- Existing entity unique IDs, configured point overrides and virtual entities are preserved.
- Automatically generated legacy `device_*` entity IDs are migrated to stable BACnet-based IDs. Custom user-assigned entity IDs remain unchanged.

## 1.1.1 - 2026-07-18

### Added

- Added a BACnet inventory readiness check during startup. The integration waits for the gateway inventory to settle before creating entities.
- Added tolerance for up to two temporarily missing configured points when the remaining relevant inventory is stable.
- Added inventory readiness samples and missing configured points to the integration diagnostics.
- Added wildcard search to the BACnet Explorer. `*` matches any sequence of characters and `?` matches one character.

### Changed

- Limited startup stability evaluation to configured and otherwise relevant BACnet points.
- Virtual entity state indicators now follow Home Assistant state changes directly.
- Adjusted push-processing performance colors for larger installations.

### Fixed

- Updated metadata and translations to pass HACS and Home Assistant Hassfest validation.
- Declared the Home Assistant HTTP dependency and marked YAML configuration as unsupported.
- Improved entity-registry override handling when a point changes between `number` and `switch` representation.
- Improved startup behavior for BACnet gateways that publish their inventory slowly.

## 1.0.0

- Initial stable release.
- Automatic BACnet object discovery and Home Assistant entity creation.
- WebSocket/COV push updates with polling fallback.
- Writable BACnet values and services for releasing priority slots.
- Integrated BACnet Explorer with entity overrides, diagnostics, history and virtual binary sensors.
