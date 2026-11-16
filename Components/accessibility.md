# SigmaOS-accessibility

**Engine:** `accessibility`  
**Category:** Utilities  
**Language:** rust

SigmaOS accessibility tools and screen reader support

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-accessibility

## API surface

- struct `AccessibilitySetting`
- struct `AccessibilityProfile`
- struct `AccessibilityDaemon`
- struct `AccessibilityStatistics`
- struct `AccessibilityExport`
- enum `AccessibilityFeature`
- fn `add_profile()`
- fn `add_setting()`
- fn `disable_feature()`
- fn `enable_feature()`
- fn `export_data()`
- fn `get_all_profiles()`
- fn `get_all_settings()`
- fn `get_current_profile()`
- fn `get_enabled_features()`
- fn `get_profile()`
- fn `get_profile_mut()`
- fn `get_setting()`
- fn `get_settings_by_feature()`
- fn `get_statistics()`
- fn `get_zoom_level()`
- fn `import_data()`
- fn `initialize()`
- fn `is_assistive_active()`
- fn `is_feature_enabled()`
- fn `new()`
- fn `remove_profile()`
- fn `set_current_profile()`
- fn `set_setting()`
- fn `set_zoom_level()`
