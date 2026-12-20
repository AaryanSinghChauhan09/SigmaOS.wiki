# SigmaOS-oh-my-zsh

**Engine:** `shell_framework`  
**Category:** Utilities  
**Language:** shell

Oh My Zsh model — .zshrc settings, plugins/themes, prompt escape tokenizer

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-oh-my-zsh

## API surface

- struct `Zshrc`
- fn `parse_zshrc()`
- fn `has_plugin()`
- fn `theme_name()`
- struct `PromptSegment`
- struct `Theme`
- fn `parse_theme()`
- fn `tokenize_prompt()`
- fn `token_meaning()`
- fn `render_prompt()`
- struct `Plugin`
- fn `parse_plugin_manifest()`
- fn `plugin_closure()`
- fn `find_backend()`
- fn `run_backend()`
