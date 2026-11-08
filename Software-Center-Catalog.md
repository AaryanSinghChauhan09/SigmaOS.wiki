# SigmaOS software-center catalog

`SigmaOS-software-center` currently provides an application catalog API, not an
installer. Package download, signature verification, dependency resolution,
and privileged installation remain owned by package-manager components.

- `add_listing()` trims and validates IDs and titles and rejects duplicate IDs.
- `get()` queries an exact application ID.
- `search_title()` finds case-insensitive title substrings; an empty query
  returns no results.
- `flatpak_listings()` filters listings by source without exposing mutable
  catalog storage.
- `remove()` removes a listing by exact ID.

These boundaries keep discoverability separate from package execution and
installation policy.

See [SigmaOS-software-center](https://github.com/AaryanSinghChauhan09/SigmaOS-software-center)
and its [component registry entry](Component-SigmaOS-software-center.md).
