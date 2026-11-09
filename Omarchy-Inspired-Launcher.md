# Omarchy inspired launcher search

SigmaOS launcher search accepts ordered character matches without allocating
temporary query buffers, so users can type compact queries such as `fbr` to
find **Firefox Browser**. Matches that keep query characters adjacent or begin
at a word boundary rank ahead of more scattered matches. Exact, prefix,
substring, and keyword matches keep their stronger ranking. Empty queries and
queries with missing characters return no fuzzy match.

This follows the keyboard first workflow of Omarchy's Walker launcher while
remaining part of SigmaOS's native `AppLauncher`. It adds no dependency and
does not start applications itself; execution remains the responsibility of
the launcher integration.

Implementation: [`SigmaOS-launcher`](https://github.com/AaryanSinghChauhan09/SigmaOS-launcher),
`src/launcher/app_launcher.rs`, function `AppEntry::fuzzy_score`. The umbrella
repository carries the same implementation at `src/launcher/app_launcher.rs`.
