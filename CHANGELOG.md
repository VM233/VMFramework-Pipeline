# Changelog

## [3.0.34] - 2026-12-10

- Discover GamePrefab and project-tool types through VMCore's current Unity assembly listing.

## [3.0.33] - 2026-10-26

- Reject non-Prefab GameItem types that the real runtime factory cannot create:
  abstract/interface/open types, incompatible types and missing public default
  constructors. Keep configuration-only and native Prefab construction semantics.
- Add exact abstract generic event and corrected concrete-event regression cases.

## [3.0.32] - 2026-10-25

- Preserve native ownership of unique runtime panel creation; reject early open/bind with ui_panel_initialization_pending instead of corrupting initialization.
- Reject mismatched exact panel identities and ambiguous item-session panel selection; reopen the selected existing instance.
- Add focused native registry and selector regression tests; document lifecycle and creation boundaries.

## [3.0.31] - 2026-10-23

- Require Automation 0.6.260 for logical JSON DOM response normalization through
  the shared project-tool transport. Domain schemas and framework tools are unchanged.

All notable changes to this package are documented here.

## [3.0.30] - 2026-10-19

- Describe shared managed objects with an exact JSON Pointer reference to their
  first descriptor, preserving target identity without calling acyclic aliases
  cycles or recursively expanding repeated graphs. Actual ancestor cycles use
  that same reference product.
- Cover shared arrays, separate equal arrays and a genuine self-cycle while
  retaining native identity and exact scalar transaction regressions.

## [3.0.29] - 2026-10-19

### Fixed

- Create native scalar and rename transaction fixtures in an actual authoritative
  GeneralSetting search folder. Projects with a configured settings directory
  retain the same registration prerequisite and native save/readback assertions.

## [3.0.28] - 2026-10-19

### Fixed

- Compare GamePrefab scalar evidence as exact native typed values in update
  diffs and rollback verification. Adjacent floating-point values and values
  with equal display strings no longer disappear from change evidence.
- Return typed before/after diff values and explicit presence flags so absent
  members remain distinct from present null values.
- Cover the saved Rect boundary witness, adjacent doubles, scalar type/null
  collisions, empty collections and the native save/import/readback transaction.

## [3.0.27] - 2026-10-13

### Fixed

- Emit exact native Unity Object file IDs as invariant decimal strings in GamePrefab
  inspection and update snapshots. Numeric JSON transports can no longer round
  64-bit Sprite and Prefab references before a subsequent structured update.
- Cover native Prefab child identity through the production inspection descriptor
  and Automation transport conversion.

## [3.0.26] - 2026-10-09

### Fixed

- Preserve persistent asset identity during native serialization verification. Read the
  saved disk graph into an independent native copy and release that copy, rather than
  unloading assets still referenced by GeneralSettings, providers or Inspectors.
- Cover later parent saves and both parent/target batch orders with reference-identity
  regressions alongside existing native value, cycle, null and source-hash checks.

## [3.0.25] - 2026-10-06

### Changed

- Align the shared Automation minimum with 0.6.136, which attributes rejected
  native Editor captures using structured foreground-window observations.

## [3.0.24] - 2026-10-04

### Added

- Allow settings creation to materialize newly declared global setting files through
  the framework owner and verify their Addressables entries before binding
  GeneralSettings. Existing file identities and references remain authoritative.

## [3.0.23] - 2026-10-04

### Fixed

- Classify project-file writes as mutation in the complete catalog regression,
  covering serialization snapshot capture without mislabeling it as read-only.

## [3.0.22] - 2026-10-03

### Fixed

- Include the existing serialization snapshot capture and apply tools in the
  complete catalog regression, alongside new-project settings creation.

## [3.0.21] - 2026-10-03

### Fixed

- Put the GeneralSetting binding data product in its own source file to satisfy
  the shared C# policy without changing the public creation contract.

## [3.0.20] - 2026-10-03

### Added

- Expose `create-missing-general-settings` for new-project configuration through
  the official CLI. Reuse the framework authoring owner, preserve existing asset
  identities, and return every saved binding after synchronous import.

## [3.0.19] - 2026-10-03

### Fixed

- Use a LocalizedGamePrefab fixture when testing inherited creation localization;
  the identity-only fixture does not own a localized name.

## [3.0.18] - 2026-10-03

### Fixed

- Use the same serialized-value conversion for GamePrefab creation and updates,
  including nested localization, managed-reference descriptors, typed collections,
  inherited members and exact Unity Object references. Remove the separate
  primitive-only creation converter.
- Document the shared value contract in the creation schema and cover creation
  identity rejection, nested values, nulls and exact asset references in regression tests.

## [3.0.17] - 2026-09-19

### Changed

- Require VMFramework 9.0.0 after configuration lifecycle ownership moved from
  `BaseConfig` to narrow interfaces and explicit owners.

## [3.0.16] - 2026-09-14

### Fixed

- Disambiguate NUnit assertions from VMCore assertions in GamePrefab validation
  tests now that the test assembly directly references VMCore.

## [3.0.15] - 2026-09-14

### Fixed

- Reference VMCore from the Editor test assembly so local VisualElementPath
  generator regression tests compile against their IController contract.

## [3.0.14] - 2026-09-14

### Fixed

- Validate local VisualElementPath fields against their nearest authored entry
  generator, including parent-only paths. Generated entries no longer need
  runtime preview instances in the panel tree to pass validation.
- Reuse one generated tree per provider within each panel audit, and report
  missing local providers without substituting the panel root.

## [3.0.13] - 2026-09-13

### Changed

- Require Automation 0.6.13, including complete Editor capture geometry,
  foreground/repaint ordering and inspected public capture acceptance.

## [3.0.12] - 2026-09-13

### Changed

- Require Automation 0.6.10 for retained Editor window capture and its exact
  capture-mode, result and side-effect contracts.

## [3.0.11] - 2026-09-13

### Changed

- Require Automation 0.6.9 so Test Runner details survive package-workflow
  assembly reloads with incremental result publication.

## [3.0.10] - 2026-09-13

### Changed

- Require Automation 0.6.8 so performance captures can explicitly retire
  retained Profiler frames through the published command contract.

## [3.0.9] - 2026-09-12

### Changed

- Require VMFramework 8.0.2 so container preflight also admits expandable slots
  before the first item is inserted.

## [3.0.8] - 2026-09-12

### Changed

- Require Automation 0.6.3 so cooperative project tools can retain their
  cancellation identity between durable job steps.

## [3.0.7] - 2026-09-12

### Changed

- Require Unity Automation 0.6.2 so shared build and Editor command contracts
  publish their actual effects and build polling binds its target project.

## [3.0.6] - 2026-09-10

### Changed

- Require Unity Automation 0.6.1 for identity-preserving in-place PNG resize
  and exact inherited property reversion in Prefab transactions.

## [3.0.5] - 2026-09-10

### Changed

- Require Unity Automation 0.5.0 for direct asset import with in-memory PNG
  resize, final-content dedupe, verified receipts and transaction rollback.

## [3.0.4] - 2026-09-10

### Fixed

- Require Unity Automation 0.4.1 with the complete image resize result contract.

## [3.0.3] - 2026-09-10

### Changed

- Require Unity Automation 0.4.0 so framework consumers share the published
  typed PNG preparation command and the existing asset import lifecycle.

## [3.0.2] - 2026-09-09

### Fixed

- Report rendered runtime panels as visible independently of their input-enabled state.
  Non-interactive Tooltips retain `uiEnabled=false` while `actuallyVisible` follows their
  open state, active hierarchy, panel attachment and resolved rendering styles.

## [3.0.1] - 2026-09-05

### Fixed

- Materialize captured inline null values and collections using Unity's native representation
  before verified migration saves, while preserving null managed and Unity object references.

## [3.0.0] - 2026-09-05

### Changed

- Require VMFramework 7 and VMCore 1.0.2; remove the test assembly's Odin serializer reference.
- Restore native serialization callbacks after filling captured fields, preserving Localization
  table references by name and GUID. Current fields explicitly marked NonSerialized retire old
  runtime cache values during migration.

### Tests

- Cover localized references and transient runtime values in verified asset round trips.

## [2.4.1] - 2026-09-05

### Fixed

- Declare snapshot application transactions with Automation's canonical mechanics so the
  public command is accepted by catalog discovery.

## [2.4.0] - 2026-09-05

### Changed

- GamePrefab field inspection now follows Unity's field and managed-reference contract.
- Provider fixtures use the settings owner's mutation API; staged graph restore maps the
  former provider interface list to its native Unity object references.

### Fixed

- Reference Newtonsoft.Json in the snapshot test assembly.

## [2.3.2] - 2026-09-05

### Fixed

- Capture public readonly authoring fields in legacy object graphs; native readback must
  account for their values instead of silently omitting them from migration evidence.

## [2.3.1] - 2026-09-05

### Fixed

- Give the snapshot round-trip fixture a standalone ScriptableObject script so Unity can
  resolve its MonoScript when reloading the saved asset.
- Restore the pre-native GamePrefab tag and input-action fields into their current native fields
  during the staged migration.

## [2.3.0] - 2026-09-05

### Added

- Staged serialization migration commands capture complete authoring graphs and apply them
  with source-hash checks, native save/import/readback verification, and per-asset rollback.
- Focused tests cover shared cyclic references, native Unity values, Unity asset references,
  and rejection of concurrent source changes.

## [2.2.0] - 2026-08-31

### Added

- Make `vmframework/validate-game-prefabs` enforce the framework's existing
  Prefab-name-to-GamePrefab-id alignment rule, including each config's declared
  id suffix.
- Report `prefab_name_id_mismatch` with the referenced Prefab path/name and the
  id derived from that name, plus a complete `prefabNameMismatchCount`
  aggregate for CI and CLI consumers.

## [2.1.5] - 2026-08-31

### Fixed

- Resolve path-only Unity Object updates to the asset's authoritative main
  object, so Prefab `GameObject` fields cannot silently bind an arbitrary child.
- Accept the emitted `assetPath`/`guid`/`fileID` descriptor when callers need an
  exact subasset identity, and reject ambiguous path-only subasset references.

## [2.1.4] - 2026-08-29

### Fixed

- Require VM Unity Automation 0.3.62 so framework adoption uses exact assembly
  output identities and Unity 6-compatible CleanBuildCache terminal evidence.

## [2.1.3] - 2026-08-29

### Fixed

- Require VM Unity Automation 0.3.61 so framework package adoption accepts
  Unity's documented CleanBuildCache rebuild only after every expected assembly
  has both build-start and precise terminal callback evidence.

## [2.1.2] - 2026-08-29

### Fixed

- Require VM Unity Automation 0.3.60 so framework project-tool adoption uses
  durable clean-compilation jobs that prove every expected script assembly
  actually completed.
- Normalize the 2.1.1 GamePrefab validation sources and regression fixture
  through the package's deterministic Unity GUID owner.

## [2.1.1] - 2026-08-28

### Fixed

- Make `vmframework/validate-game-prefabs` compare every discoverable config
  with the runtime `GlobalSettingCollector` provider graph, report
  `unregistered_game_prefab`, and expose registered/unregistered aggregate
  counts so orphan wrappers can no longer pass the final audit.

## [2.1.0] - 2026-08-21

### Added

- Add the read-only `vmframework/validate-game-prefabs` project tool. It scans
  every discoverable GamePrefab Wrapper and reports null configs plus missing,
  destroyed, or unreadable `IPrefabProvider.Prefab` references with bounded
  structured issues and complete aggregate counts.

## [2.0.3] - 2026-08-21

### Fixed

- Serialize destroyed Unity object references as explicit diagnostic values
  instead of dereferencing them and aborting GamePrefab inspect/update tools.

## [2.0.2] - 2026-08-21

### Fixed

- Require VM Unity Automation 0.3.23 so framework project tools share the
  corrected VFX Block Activation Slot contract.

## [2.0.1] - 2026-08-20

### Fixed

- Require VM Unity Automation 0.3.1 so framework project tools consume the
  corrected request-metadata boundary.

## [2.0.0] - 2026-08-20

### Changed

- Require VM Unity Automation 0.3.0 and publish its renamed Automation-owned
  schema extensions through framework project-tool contracts.
- Remove the final retired-transport terminology from current package history.

## [1.1.3] - 2026-08-20

### Fixed

- Require VM Unity Automation 0.2.4 after removal of the last retired
  transport-route metadata.

## [1.1.2] - 2026-08-20

### Fixed

- Require VM Unity Automation 0.2.3 so all framework contracts compile against
  the complete transport-neutral public API.

## [1.1.1] - 2026-08-20

### Fixed

- Require VM Unity Automation 0.2.1 with the corrected split-contract compile
  surface.

## [1.1.0] - 2026-08-20

### Changed

- Require VM Unity Automation 0.2.0 and its transport-neutral public API after
  removal of the retired route and type surface.

## [1.0.3] - 2026-08-20

### Fixed

- Require VM Unity Automation 0.1.7 so the framework package owner survives
  adaptation into the bounded CLI catalog.

## [1.0.2] - 2026-08-20

### Fixed

- Declare the package owner once at assembly scope for thread-safe background
  catalog discovery through VM Unity Automation 0.1.6.

## [1.0.1] - 2026-08-20

### Changed

- Require VM Unity Automation 0.1.5 so CLI discovery reports this package as
  the owner of its 28 framework project tools.

## [1.0.0] - 2026-08-20

### Added

- Publish 28 VMFramework-aware project contracts through the bounded
  `VMUnityAutomation` catalog consumed by the official Unity CLI Pipeline.
- Cover GamePrefabs, GameTags, UI panels, properties, runtime sessions,
  procedures, Logic Ticks, configuration, and reference tracing.
- Preserve exact input/output schemas, side effects, lifecycle requirements,
  stable errors, data-product links, persistent jobs, and transactional
  GamePrefab evidence without registering one top-level CLI command per tool.

### Changed

- Replace the former server-bound package identity with the transport-neutral
  `com.vm233.vmframework-pipeline` package and `VMFramework.Pipeline.Editor`
  assembly.
- Require `com.vm233.unity-automation` 0.1.4 and use package-owned deterministic
  Unity GUIDs so migration can be resolved without asset identity collisions.
- Split independent lifecycle and command owners into one top-level type per
  source file.

### Removed

- Remove the companion server, host configuration, direct-route publication,
  and legacy transport terminology from the package contract.
