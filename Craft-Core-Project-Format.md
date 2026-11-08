# SigmaOS Craft Core project format

`SigmaOS-craft-core` supplies a format-independent project manifest, safe
project-relative asset references, and a registry for file-format plugins.
Craft applications can share one project model while each plugin owns its
format-specific import and export behavior.

## Architecture

- `ProjectManifest` owns project identity, schema version, and asset records.
- `ProjectAsset` validates stable IDs, media types, and relative paths. Absolute
  paths, parent traversal, and platform-specific backslashes are rejected.
- `ProjectFormatRegistry` maps normalized extensions to injected
  `ProjectFormatPlugin` implementations. Registration validates IDs and all
  extensions before changing registry state.
- Import validates plugin output before returning it; export validates the
  manifest before handing it to a plugin.
- The core has no file-format dependency and performs no file I/O. Applications
  own storage, access policy, and user-facing workflow.

## Validation

`cargo test` covers unsafe path rejection, duplicate asset handling, plugin
dispatch, registry collision behavior, and component lifecycle behavior.

Source: [SigmaOS-craft-core](https://github.com/AaryanSinghChauhan09/SigmaOS-craft-core).
