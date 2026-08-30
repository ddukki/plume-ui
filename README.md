# plume-ui

Shared Sass component library extracted from Library. Provides tokenized, themeable BEM components for both Library and QuackDown.

## Usage

```scss
// 1. Import tokens, primitives, and components
@use 'plume-ui/sass' as *;

// 2. Import a theme (one of: library, quackdown-light, quackdown-dark)
@use 'plume-ui/sass/themes/quackdown-light';
```

## Themes

| Theme | Description |
|-------|-------------|
| `themes/library.scss` | Library's original mallard leather theme |
| `themes/quackdown-light.scss` | QuackDown light mode (warm alabaster) |
| `themes/quackdown-dark.scss` | QuackDown dark mode (warm dark) |

## Token System

**Structural tokens** (SCSS variables, compile-time):
- `$du-space-*` — spacing scale
- `$du-radius-*` — border radii
- `$du-z-*` — z-index layers
- `$du-transition-*` — animation durations
- `$du-font-size-*`, `$du-font-weight-*`, `$du-line-height-*` — typography scale
- `$du-breakpoint-*` — responsive breakpoints

**Theme tokens** (CSS custom properties, runtime-switchable):
- `--du-color-*` — colors, gradients
- `--du-font-*` — font families

Use the `color()` function in components: `color('gold')` resolves to `var(--du-color-gold)`.

## Font Import

The package does **not** include font imports. Consumers must import fonts themselves:

```scss
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Zilla+Slab:wght@400;500;600;700&display=swap');
```

## Runtime Theme Toggle

```js
document.documentElement.dataset.theme = 'dark'; // or 'light'
```

Custom properties swap instantly without CSS reload.
