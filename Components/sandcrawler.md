# SigmaOS-sandcrawler

**Engine:** `unknown`  
**Category:** Unclassified  
**Language:** rust

SigmaOS sandcrawler component (Arch Linux inspired) (upstream: gitlab.archlinux.org/archlinux/sandcrawler)

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-sandcrawler

## API surface

- enum `LintError`
- struct `Assignment`
- struct `PkgbuildDoc`
- fn `get()`
- fn `has()`
- fn `get_all()`
- fn `has_function()`
- fn `parse_pkgbuild()`
- fn `parse_pkgbuild_file()`
- enum `Severity`
- enum `Rule`
- struct `Diagnostic`
- struct `LintReport`
- fn `errors()`
- fn `has_errors()`
- fn `for_rule()`
- fn `lint_pkgbuild()`
- fn `lint_pkgbuild_text()`
