# Decoupled Theming & Multi-Color-Scheme Standards

Back to [SKILL.md](../SKILL.md).

## 1. Core Principle: Zero Theme Pollution in Feature Widgets

Widgets describe **semantic intent**, never colors, fonts, or brightness checks. Adding **Dark Mode**, **High Contrast**, **seasonal schemes**, or **white-label brand themes** must touch **only** the theme module — **zero edits** inside `features/*/presentation/`.

## 2. Folder Structure (`app/theme/` + `ThemeCubit`)

```text
lib/app/theme/
├── app_theme_id.dart              # Enum / extension type of supported schemes (defaultBrand, ocean, highContrast)
├── theme_registry.dart            # Maps (AppThemeId, Brightness) -> ThemeData (single swap point)
├── theme_builder.dart             # Assembles Material 3 ThemeData + ColorScheme + extensions + component themes
├── palettes/                      # PRIVATE raw color scales (never imported by feature widgets!)
│   ├── neutral_palette.dart
│   ├── brand_a_palette.dart
│   └── high_contrast_palette.dart
├── tokens/                        # Public semantic ThemeExtensions (implement copyWith + lerp!)
│   ├── app_color_tokens.dart      # surface, surfaceElevated, textPrimary, textMuted, success, warning, danger, border
│   ├── app_typography_tokens.dart # Semantic text roles paired with flutter_gen fonts
│   ├── app_spacing_tokens.dart    # xs/sm/md/lg/xl spacing & radii
│   └── theme_context_x.dart       # context.colors, context.textTokens, context.spacing, context.radius
├── components/                    # Centralized M3 component themes (zero inline styling in screens)
│   ├── app_button_theme.dart
│   ├── app_input_theme.dart
│   └── app_card_theme.dart
└── cubit/
    └── theme_cubit.dart           # Persists ThemeMode + AppThemeId via plug-and-play PreferencesService
```

## 3. Non-Negotiable Rules

1. **No Raw Colors or Styles in Features:** Ban `Color(0xFF...)`, `Colors.red`, inline `TextStyle(...)`, and imports of `palettes/*` inside `features/`. Always use `Theme.of(context).colorScheme` or `context.colors` / `context.textTokens` / `context.spacing`.
2. **Ban `isDark` Branching in Widgets:** Never write `brightness == Brightness.dark ? x : y` in feature UI. Express differences as semantic tokens inside each scheme's `AppColorTokens` instance.
3. **Every `ThemeExtension` Implements `copyWith` + `lerp`:** Ensures smooth animated transitions when switching between Light, Dark, or custom color schemes at runtime.
4. **Centralized Component Themes:** Configure `FilledButtonThemeData`, `InputDecorationTheme`, `CardThemeData`, `AppBarTheme`, and `NavigationBarThemeData` once in `components/`. Screens simply compose standard M3 widgets.
5. **Typed `BuildContext` Accessors:** Expose `context.colors`, `context.textTokens`, `context.spacing`, and `context.radius` — never repeat verbose `Theme.of(context).extension<AppColorTokens>()!`.
6. **SDUI & Multi-Form-Factor Alignment:** `SduiTokenResolver` (when [sdui.md](./sdui.md) is enabled) maps semantic enums (`SduiTone`, `SduiSpacing`, `SduiTextRole`) directly into the exact same `AppColorTokens` / `AppSpacingTokens`. Multiple UI shells (iPhone, iPad, Desktop Web, Windows) share one `ThemeRegistry`.
7. **Persistence via Adapter:** `ThemeCubit` persists `{themeMode, themeId}` through the cross-platform `PreferencesService` interface (works on Android, iOS, Web, Desktop; no direct `SharedPreferences` import).
8. **Accessibility & Contrast:** Verify **WCAG AA** contrast (`>= 4.5:1` body text, `>= 3:1` large text/UI icons) for every scheme (Light, Dark, High Contrast) and respect `MediaQuery.textScalerOf`.
9. **Optional Asset/Icon Switching:** Keep theme-dependent assets (e.g., light vs dark logo variants) behind a small token field or helper in `app/theme/` — never scatter `isDark ? logoDark : logoLight` across pages.

## 4. Adding a New Color Scheme or White-Label Brand

1. Add a private palette file in `palettes/<scheme>_palette.dart`.
2. Build its light & dark `AppColorTokens` + `ColorScheme` mapping.
3. Register the new `AppThemeId` entry in `theme_registry.dart`.
4. Add it to the `alchemist` golden matrix — **done.** Zero feature widgets modified.

## 5. Verification & Testing

- **Unit Tests:** Test `ThemeCubit` (default system mode, toggle dark/light, switch `AppThemeId`, persists across reloads, ignores corrupted stored ID gracefully) using a fake `PreferencesService`.
- **Golden Tests (`alchemist 0.14.x`):** Snapshot core design-system primitives across **Light × Dark × custom scheme** (plus `highContrast` if shipped).
- **Static Guardrail:** Enforce via PR review / custom lint or grep CI rule that `features/` contains zero `Color(0x`, zero `palettes/` imports, and zero `Brightness.dark` ternaries.
