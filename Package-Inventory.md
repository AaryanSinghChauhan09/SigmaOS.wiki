# SigmaOS package inventory

`SigmaOS-packages` currently provides a deterministic inventory of installed
package metadata plus a separate available-package catalog and dependency
planner. It is not an installer and does not verify package artifact bytes;
those capabilities require separate backends and trust policy.

- `PackageMeta::validate()` checks nonempty name/version fields and the shape
  of a SHA-256 digest (64 hexadecimal characters). It does not hash an artifact.
- `record_installed()` validates metadata and rejects duplicate package names.
- The deprecated `install()` alias remains for source compatibility and only
  records metadata; it performs no installation.
- `get()`, `is_installed()`, and `list_installed()` provide read-only queries;
  listing order is stable by package name.
- `remove_record()` removes inventory metadata only. It does not uninstall files.
- `PackageCatalog` stores validated available-package entries separately from
  installed state. `resolve_dependency_order()` returns dependencies before
  dependents and reports missing packages, missing dependencies, duplicate
  dependencies, and cycles. Its iterative traversal avoids call-stack growth
  from deeply nested repository metadata.

The next integration boundary is an injected package backend with explicit
transaction, signature-verification, and rollback contracts.

See [SigmaOS-packages](https://github.com/AaryanSinghChauhan09/SigmaOS-packages)
and its [component registry entry](Component-SigmaOS-packages.md).
