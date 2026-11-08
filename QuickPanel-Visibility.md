# SigmaOS QuickPanel visibility

The `SigmaOS-quickpanel` crate models autohide policy separately from widget
rendering so a desktop shell can decide when to present the panel without
rebuilding its applets.

- `QuickPanel::is_visible()` is always true when `PanelConfig::autohide` is
  false.
- When autohide is enabled, visibility follows the stored reveal state.
- The host shell updates that state with `set_revealed()` in response to its
  pointer, focus, or edge-trigger policy.
- `set_autohide()` changes policy in place and retains the registered widgets.

This crate does not install input hooks or choose a reveal policy; those remain
owned by the compositor/session integration.

See [SigmaOS-quickpanel](https://github.com/AaryanSinghChauhan09/SigmaOS-quickpanel)
and its [component registry entry](Component-SigmaOS-quickpanel.md).
