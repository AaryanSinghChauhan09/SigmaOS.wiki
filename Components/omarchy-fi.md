# SigmaOS-omarchy-fi

**Engine:** `font_installer`  
**Category:** Utilities  
**Language:** `rust`

Font installer for SigmaOS inspired by Omarchy Linux

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-omarchy-fi

## API surface

- struct `FontStyle`
- struct `FontFamily`
- struct `OmarchyFonts`
- enum `FontKind`
- enum `FontError`
- fn `label()`
- fn `parse()`
- fn `new()`
- fn `family()`
- fn `families()`
- fn `enabled()`
- fn `disabled()`
- fn `of_kind()`
- fn `font_dirs()`
- fn `install()`
- fn `remove()`
- fn `enable()`
- fn `add_style()`
- fn `remove_style()`
- fn `add_alias()`
- fn `resolve()`
- fn `best_style()`
- fn `scan_system_fonts()`
- fn `render_fontconfig()`
- fn `render_fc_list()`
- fn `save_to()`
- fn `load_from()`
- fn `state_path()`
- fn `status_line()`
