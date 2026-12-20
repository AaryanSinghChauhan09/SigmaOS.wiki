# SigmaOS-accessibility

**Engine:** `accessibility`  
**Category:** Utilities  
**Language:** rust

SigmaOS accessibility tools and screen reader support

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-accessibility

## API surface

- enum `AccessibilityFeature`
- struct `AccessibilitySetting`
- struct `AccessibilityProfile`
- fn `new()`
- fn `enable_feature()`
- fn `disable_feature()`
- fn `is_feature_enabled()`
- fn `set_zoom_level()`
- fn `get_zoom_level()`
- fn `set_setting()`
- fn `get_setting()`
- fn `get_enabled_features()`
- fn `is_assistive_active()`
- struct `AccessibilityDaemon`
- fn `initialize()`
- fn `add_setting()`
- fn `get_all_settings()`
- fn `get_settings_by_feature()`
- fn `add_profile()`
- fn `remove_profile()`
- fn `get_profile()`
- fn `get_profile_mut()`
- fn `get_all_profiles()`
- fn `set_current_profile()`
- fn `get_current_profile()`
- fn `get_statistics()`
- fn `export_data()`
- fn `import_data()`
- fn `save_to()`
- fn `load_from()`
- struct `AccessibilityStatistics`
- struct `AccessibilityExport`
