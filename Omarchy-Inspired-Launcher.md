# Omarchy inspired launcher search

SigmaOS launcher search accepts ordered character matches, so users can type
compact queries such as `fbr` to find **Firefox Browser**. Matches that keep
query characters adjacent or begin at a word boundary rank ahead of more
scattered matches. Exact, prefix, substring, and keyword matches keep their
stronger ranking.

This follows the keyboard first workflow of Omarchy's Walker launcher while
remaining part of SigmaOS's native `AppLauncher`. It adds no dependency and
does not start applications itself; execution remains the responsibility of
the launcher integration.

Implementation: `src/launcher/app_launcher.rs`, function
`AppEntry::fuzzy_score`.
