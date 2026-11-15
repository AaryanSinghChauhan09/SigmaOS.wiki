# Omarchy Theme Sync Broadcaster (`omacom/omarchy-theme-sync` Parity)

## 1. Overview
The Theme Sync plugin provides seamless color synchronization between the desktop environment (Hyprland, Waybar, Wallust) and sovereign web applications.

## 2. Architecture
- **BroadcastChannel API**: Pushes theme changes across browser tabs with zero latency.
- **Custom DOM Events**: Triggers `omarchy:theme-change` events for interactive widgets.
- **Dynamic CSS Variables**: Directly updates `--bg-primary`, `--accent`, `--border`, and 16 ANSI color variables on the document root.

## 3. Usage
```javascript
// Listen for theme updates in any web client
OmarchyThemeSync.listen((themeData) => {
  console.log("Applied theme:", themeData.theme);
});
```
