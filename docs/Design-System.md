# SigmaOS Design System

This document describes the SigmaOS design system and visual identity.

## 🎨 Design Philosophy

SigmaOS follows these design principles:
- **Simplicity**: Clean, uncluttered interfaces
- **Consistency**: Uniform design across components
- **Accessibility**: Usable by everyone
- **Performance**: Fast and responsive
- **Modern**: Contemporary design language

## 🎯 Design Goals

### User Experience
- Intuitive navigation
- Clear visual hierarchy
- Predictable interactions
- Delightful animations
- Responsive design

### Technical Goals
- Efficient rendering
- Low resource usage
- Smooth animations
- Scalable UI
- Themeable components

## 🎨 Color Palette

### Primary Colors
- **Sigma Blue**: #3B82F6
- **Sigma Dark**: #1E293B
- **Sigma Light**: #F8FAFC
- **Sigma Accent**: #8B5CF6

### Semantic Colors
- **Success**: #10B981
- **Warning**: #F59E0B
- **Error**: #EF4444
- **Info**: #3B82F6

### Neutral Colors
- **Gray 50**: #F9FAFB
- **Gray 100**: #F3F4F6
- **Gray 200**: #E5E7EB
- **Gray 300**: #D1D5DB
- **Gray 400**: #9CA3AF
- **Gray 500**: #6B7280
- **Gray 600**: #4B5563
- **Gray 700**: #374151
- **Gray 800**: #1F2937
- **Gray 900**: #111827

## 🔤 Typography

### Font Families
- **Primary**: Inter
- **Monospace**: JetBrains Mono
- **System**: system-ui, -apple-system, sans-serif

### Font Sizes
- **Display**: 6rem (96px)
- **H1**: 4.5rem (72px)
- **H2**: 3.75rem (60px)
- **H3**: 3rem (48px)
- **H4**: 2.25rem (36px)
- **H5**: 1.875rem (30px)
- **H6**: 1.5rem (24px)
- **Body**: 1rem (16px)
- **Small**: 0.875rem (14px)
- **Caption**: 0.75rem (12px)

### Font Weights
- **Light**: 300
- **Regular**: 400
- **Medium**: 500
- **Semibold**: 600
- **Bold**: 700

## 📐 Spacing

### Spacing Scale
- **0**: 0
- **1**: 0.25rem (4px)
- **2**: 0.5rem (8px)
- **3**: 0.75rem (12px)
- **4**: 1rem (16px)
- **5**: 1.25rem (20px)
- **6**: 1.5rem (24px)
- **8**: 2rem (32px)
- **10**: 2.5rem (40px)
- **12**: 3rem (48px)
- **16**: 4rem (64px)
- **20**: 5rem (80px)
- **24**: 6rem (96px)

## 🔄 Components

### Buttons

#### Primary Button
- Background: Sigma Blue (#3B82F6)
- Text: White
- Padding: 0.75rem 1.5rem
- Border radius: 0.5rem
- Font weight: 500

#### Secondary Button
- Background: Transparent
- Border: 1px solid Sigma Blue
- Text: Sigma Blue
- Padding: 0.75rem 1.5rem
- Border radius: 0.5rem

#### Destructive Button
- Background: Error (#EF4444)
- Text: White
- Padding: 0.75rem 1.5rem
- Border radius: 0.5rem

### Inputs

#### Text Input
- Border: 1px solid Gray 300
- Padding: 0.75rem 1rem
- Border radius: 0.375rem
- Focus border: Sigma Blue

#### Select Input
- Border: 1px solid Gray 300
- Padding: 0.75rem 1rem
- Border radius: 0.375rem
- Focus border: Sigma Blue

### Cards
- Background: White
- Border: 1px solid Gray 200
- Border radius: 0.75rem
- Padding: 1.5rem
- Shadow: Small

### Modals
- Background: White
- Border radius: 0.75rem
- Padding: 2rem
- Shadow: Large
- Max width: 32rem

### Notifications
- **Success**: Green background
- **Warning**: Yellow background
- **Error**: Red background
- **Info**: Blue background
- Padding: 1rem
- Border radius: 0.5rem

## 🎭 Icons

### Icon System
- **Library**: Material Design Icons
- **Size**: 24px (standard)
- **Color**: Inherit from text
- **Usage**: Consistent throughout

### Icon Usage
- Use icons to support text
- Don't use icons alone
- Maintain visual consistency
- Use appropriate icon sizes

## 🖼️ Images

### Image Guidelines
- **Format**: SVG (preferred), PNG, JPEG
- **Size**: Optimized for web
- **Alt text**: Always provide
- **Responsive**: Use appropriate sizes

### Image Styles
- **Rounded**: Border radius 0.5rem
- **Circle**: Border radius 50%
- **Cover**: Object-fit cover
- **Contain**: Object-fit contain

## 🌙 Themes

### Light Theme
- Background: Gray 50 (#F9FAFB)
- Surface: White (#FFFFFF)
- Text: Gray 900 (#111827)
- Border: Gray 200 (#E5E7EB)

### Dark Theme
- Background: Gray 900 (#111827)
- Surface: Gray 800 (#1F2937)
- Text: Gray 50 (#F9FAFB)
- Border: Gray 700 (#374151)

### Theme Switching
- Respect system preference
- Allow manual override
- Smooth transitions
- Persist user choice

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: 1024px - 1280px
- **Large Desktop**: > 1280px

### Responsive Patterns
- Mobile-first approach
- Fluid layouts
- Flexible typography
- Touch-friendly targets
- Adaptive components

## ⚡ Animations

### Animation Principles
- Purposeful motion
- Smooth transitions
- Performance optimized
- Respect user preferences
- No jarring movements

### Animation Durations
- **Fast**: 150ms
- **Normal**: 300ms
- **Slow**: 500ms

### Easing Functions
- **Ease In**: cubic-bezier(0.4, 0, 1, 1)
- **Ease Out**: cubic-bezier(0, 0, 0.2, 1)
- **Ease In Out**: cubic-bezier(0.4, 0, 0.2, 1)

## ♿ Accessibility

### Color Contrast
- **WCAG AA**: 4.5:1 contrast ratio
- **WCAG AAA**: 7:1 contrast ratio
- Verify all color combinations

### Keyboard Navigation
- Tab order logical
- Focus indicators visible
- Keyboard shortcuts documented
- No keyboard traps

### Screen Readers
- Semantic HTML
- ARIA labels where needed
- Alt text for images
- Descriptive link text

### Other Considerations
- Touch targets: 44px minimum
- Text scaling: Support 200%
- Color blindness: Test with simulators
- Motion: Respect prefers-reduced-motion

## 📐 Layout

### Grid System
- **Columns**: 12
- **Gutter**: 1rem
- **Max width**: 1280px
- **Centered**: Auto margins

### Container
- **Small**: 640px
- **Medium**: 768px
- **Large**: 1024px
- **XL**: 1280px

## 🔧 Implementation

### CSS Variables
```css
:root {
  --color-primary: #3B82F6;
  --color-dark: #1E293B;
  --color-light: #F8FAFC;
  --spacing-1: 0.25rem;
  --spacing-2: 0.5rem;
  --spacing-4: 1rem;
  --font-primary: 'Inter', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

### Component Libraries
- GTK: CSS-based theming
- Qt: QSS stylesheets
- Web: CSS/SCSS
- Rust: styling libraries

## 📚 Resources

- [Hardware Compatibility](Hardware-Compatibility.md) - Hardware compatibility
- [Installation](Installation.md) - Installation guide
- [Contributing](Contributing.md) - Contribution guidelines

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
