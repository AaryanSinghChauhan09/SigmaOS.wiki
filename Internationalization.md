# SigmaOS Internationalization Guide

This guide covers internationalization (i18n) and localization (l10n) for SigmaOS.

## 🌍 Overview

SigmaOS aims to be accessible to users worldwide through comprehensive internationalization and localization support.

## 🎯 Goals

### Internationalization (i18n)
- Separate code from content
- Support multiple languages
- Support multiple locales
- Handle text direction (LTR/RTL)
- Support date/time formats
- Support number formats
- Support currency formats

### Localization (l10n)
- Translate UI strings
- Translate documentation
- Localize date/time
- Localize numbers
- Localize currency
- Cultural adaptation

## 📋 Supported Languages

### Currently Supported
- **English (en)**: Primary language, complete support

### Planned Support
- **Spanish (es)**
- **French (fr)**
- **German (de)**
- **Chinese (zh)**
- **Japanese (ja)**
- **Korean (ko)**
- **Russian (ru)**
- **Portuguese (pt)**
- **Arabic (ar)**
- **Hindi (hi)**
- And more...

## 🔧 Technical Implementation

### Translation Files

#### i18n File Format
```toml
# locales/en-US.toml
[ui]
welcome = "Welcome to SigmaOS"
settings = "Settings"
logout = "Log Out"

[messages]
error_occurred = "An error occurred"
success = "Operation successful"
```

#### Code Integration
```rust
use i18n::t;

fn show_welcome() {
    let message = t("ui.welcome");
    println!("{}", message);
}
```

### Translation Process

#### Adding New Strings
1. Add string to source locale (en-US)
2. Add context for translators
3. Mark string for translation
4. Update translation files

#### Translating Strings
1. Clone translation repository
2. Update locale file
3. Submit pull request
4. Review with community

## 📅 Date and Time

### Supported Formats
- **Short Date**: MM/DD/YYYY or DD/MM/YYYY
- **Long Date**: Month DD, YYYY
- **Time**: HH:MM AM/PM or 24-hour
- **Relative**: "2 hours ago"

### Time Zones
- System time zone
- User time zone preference
- Automatic time zone detection
- Time zone conversion

## 🔢 Number Formatting

### Decimal Separators
- **US/UK**: 1,234.56
- **Europe**: 1.234,56
- **India**: 1,23,456.78

### Number Grouping
- Thousands separators
- Indian numbering system
- Scientific notation

## 💰 Currency Formatting

### Supported Currencies
- USD: $1,234.56
- EUR: €1.234,56
- GBP: £1,234.56
- JPY: ¥1,235
- INR: ₹1,234.56
- And more...

### Currency Codes
- ISO 4217 currency codes
- Symbol display
- Code display option

## 📝 Text Direction

### LTR (Left-to-Right)
- English
- Spanish
- French
- German
- Most languages

### RTL (Right-to-Left)
- Arabic
- Hebrew
- Persian
- Urdu

### Bidirectional
- Mixed LTR/RTL content
- Auto-detection
- Manual override

## 🎨 UI Adaptation

### Font Support
- **Latin fonts**: Inter, Roboto
- **CJK fonts**: Noto Sans CJK
- **Arabic fonts**: Noto Sans Arabic
- **Indic fonts**: Noto Sans Devanagari

### Layout Adaptation
- Text expansion
- Text contraction
- RTL layout mirroring
- Line height adjustment

## 🗣️ Keyboard Layouts

### Supported Layouts
- US QWERTY
- UK QWERTY
- German QWERTZ
- French AZERTY
- And many more...

### Input Methods
- IME for CJK languages
- Arabic input
- Indic input methods
- Phonetic input

## 📚 Documentation Translation

### Wiki Translation
- Translate main wiki pages
- Translate API documentation
- Translate guides
- Translate tutorials

### Translation Guidelines
- Maintain technical accuracy
- Use appropriate terminology
- Keep formatting consistent
- Preserve code examples

## 🤝 Contributing Translations

### How to Translate
1. Join translation team
2. Choose language
3. Get translation files
4. Translate strings
5. Submit for review
6. Review and iterate

### Translation Tools
- **PO files**: Standard gettext format
- **Weblate**: Web-based translation platform
- **Crowdin**: Translation management
- **Manual**: Direct file editing

### Quality Assurance
- Peer review
- Native speaker review
- Automated checks
- Context validation

## 🧪 Testing Translations

### Testing Checklist
- [ ] All strings translated
- [ ] No placeholder text
- [ ] Text fits in UI
- [ ] Dates formatted correctly
- [ ] Numbers formatted correctly
- [ ] Currency formatted correctly
- [ ] RTL layout works
- [ ] Keyboard layout works

### Testing Tools
- Pseudo-localization
- RTL testing
- Length testing
- Context testing

## 📊 Translation Status

### Tracking
- Translation percentage per language
- String count per language
- Review status
- Last update date

### Status Display
- In wiki documentation
- In translation platform
- In development tools

## 🔗 Resources

- [Community](Community.md) - Community guide
- [Contributing](Contributing.md) - Contribution guidelines
- [Design System](Design-System.md) - Design system

---

**Last Updated:** 2026-10-26
**Generated with [Devin](https://devin.ai)**
