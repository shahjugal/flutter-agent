# Adaptive Multi-Form-Factor UI & Composable Shell Rules

Back to [SKILL.md](../SKILL.md).

## 1. Two-Level Adaptive Strategy

Combine **both** levels cleanly — never rely on one size-hack for every device:

1. **Intra-Shell Scaling (Same Layout Family)** — For small dimension deltas within the same layout (e.g., compact 3.5" vs 4" phone), use `Flex`/`Expanded`, fluid padding, and clamped `MediaQuery.textScalerOf` (or optional `flutter_screenutil` on mobile-only fixed-frame designs).
2. **Inter-Shell Switching (Runtime UI Selection)** — When size, aspect ratio, orientation, or input mode crosses a meaningful threshold (e.g., tall Pro Max phone, iPad Split View, Windows/Web landscape), swap to a **different presentation widget/shell at runtime** via `AdaptiveShellResolver` — **all shells bind to the exact same `Bloc`, `UseCase`s, and `Command`s** (see [state-and-commands.md](./state-and-commands.md)).

## 2. Rule Input: `ViewportProfile` (Never Sniff Device Models)

Evaluate measurable capabilities and geometry — **never** hardcode device model names like `"iPhone 18 Pro Max"` (breaks on future hardware, Split View, and resizable Web/Desktop windows):

```text
ViewportProfile:
- width, height, shortestSide, longestSide   (logical pixels via LayoutBuilder)
- aspectRatio                                (width / height)
- orientation                                (portrait | landscape)
- platformClass                              (mobile | desktop | web)
- inputMode                                  (touch | pointerAndKeyboard)
- textScaleFactor                            (from MediaQuery.textScalerOf)
- experimentTreatment                        (optional, from ExperimentService)
```

## 3. Composable Rule Engine (`AdaptiveShellResolver`)

Define reusable, **ordered, first-match-wins** composite rules in `app/adaptive/` (and allow features to register extra rules cleanly):

- **`UiProfile` semantic classes** (extendable per project):
  `ultraCompact` (very small phones / narrow split panes), `compact`, `compactExpanded` (large/tall flagship phones where extra density or bottom-bar layout makes sense), `medium` (tablets / foldables / narrow desktop), `expanded` (landscape tablet / desktop web), `wideDesktop`.
- **Composable predicates (`ShellRule`)**: Combine predicates with clear combinators (`allOf`, `anyOf`, `not`) — e.g.:
  - `width < 360` → `ultraCompact` shell
  - `width >= 430 && orientation == portrait && inputMode == touch` → `compactExpanded` shell (larger flagship phone layout)
  - `width >= 840 && inputMode == pointerAndKeyboard` → `expanded` desktop/Windows shell (navigation rail, keyboard shortcuts, dense tables)
  - `experimentTreatment == 'T1'` → experiment-gated shell variant (runtime WebLab override!)
- **Mandatory Default Fallback:** Every resolver ends with a guaranteed fallback shell so no viewport/window size can ever throw or render blank.
- **Avoid Rebuild Storms:** Memoize the resolved `UiProfile` / shell key inside the `LayoutBuilder` wrapper so resizing a Desktop Web window only swaps/rebuilds when the **matched rule ID changes**, not on every pixel drag.

## 4. Folder Layout

```text
lib/app/adaptive/
├── viewport_profile.dart          # Immutable value object built from BoxConstraints + MediaQuery
├── ui_profile.dart                # Semantic layout profile enum (ultraCompact .. wideDesktop)
├── shell_rule.dart                # Composable rule & predicate helpers (allOf/anyOf/not)
├── adaptive_shell_resolver.dart   # Ordered first-match-wins resolver + default fallback
└── adaptive_builder.dart          # Thin widget building ViewportProfile via LayoutBuilder
```

## 5. Rules & Testing

- **Zero Business Logic in Shells:** Each shell (`*_compact_view.dart`, `*_desktop_view.dart`, etc.) is pure presentation forwarding events/commands to the shared feature `Bloc`.
- **Cross-Shell Parity:** Every shell consumes the same `ThemeRegistry` tokens ([theming.md](./theming.md)), `gen_l10n` strings, `TestKeys`, and `Semantics(identifier:)`.
- **Tests:**
  - Pure unit tests for `AdaptiveShellResolver` covering edge dimensions (`320×480`, `320×568`, `440×956`, `768×1024`, `1440×900`, Split View resize, high text scale, `ExperimentService` override, and fallback).
  - Widget / `alchemist` golden tests for each registered shell variant using the exact same `Bloc` mock/fake.
