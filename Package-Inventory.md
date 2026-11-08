# SigmaOS package inventory

`SigmaOS-packages` currently provides a deterministic inventory of installed
package metadata. It is not an installer and does not verify package artifact
bytes; both capabilities require separate backends and trust policy.

- `PackageMeta::validate()` checks nonempty name/version fields and the shape
  of a SHA-256 digest (64 hexadecimal characters). It does not hash an artifact.
- `record_installed()` validates metadata and rejects duplicate package names.
- The deprecated `install()` alias remains for source compatibility and only
  records metadata; it performs no installation.
- `get()`, `is_installed()`, and `list_installed()` provide read-only queries;
  listing order is stable by package name.
- `remove_record()` removes inventory metadata only. It does not uninstall files.

The next integration boundary is an injected package backend with explicit
transaction, signature-verification, and rollback contracts.

See [SigmaOS-packages](https://github.com/AaryanSinghChauhan09/SigmaOS-packages)
and its [component registry entry](Component-SigmaOS-packages.md).
