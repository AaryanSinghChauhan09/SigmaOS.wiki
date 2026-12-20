# SigmaOS-apt-listchanges

**Engine:** `package_manager`  
**Category:** Package Management  
**Language:** rust

Debian changelog/news entry parser: header, metadata, urgency levels, bulleted changes (apt-listchanges-inspired). + .deb overlay packaging

Repository: https://github.com/AaryanSinghChauhan09/SigmaOS-apt-listchanges

## API surface

- enum `ComponentError`
- enum `Urgency`
- fn `parse()`
- struct `Entry`
- fn `by_urgency()`
- struct `ChangelogState`
- fn `new()`
- fn `render()`
- fn `pending()`
- fn `mark_seen()`
- fn `render_text()`
- fn `render_summary()`
