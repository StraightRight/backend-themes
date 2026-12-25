<p align="center">
  <img alt="Backend Themes logo" src="assets/backend.png" width="128">
</p>
<h1 align="center">Backend Themes</h1>

<p align="center">
  <b>48 VS Code themes built from the brand colors of Django, FastAPI, Rails, Laravel, Symfony, Spring, NestJS and ASP.NET Core.</b><br>
  Classic, Pastel and native High Contrast variants, with every palette checked for color-blind safety.
</p>

Each theme is built from one framework accent color, which is applied to the
editor interface and the syntax tokens. If you switch
from a Django project to a Spring service, you can switch your editor colors to
match.

## Themes

| Framework | Accent | Classic | Pastel | High Contrast |
| --------- | ------ | ------- | ------ | ------------- |
| **Django** | `#44B68A` | Django Dark, Django Light | Django Pastel Dark, Django Pastel Light | Django High Contrast Dark, Django High Contrast Light |
| **FastAPI** | `#00998B` | FastAPI Dark, FastAPI Light | FastAPI Pastel Dark, FastAPI Pastel Light | FastAPI High Contrast Dark, FastAPI High Contrast Light |
| **Rails** | `#FF2E2E` | Rails Dark, Rails Light | Rails Pastel Dark, Rails Pastel Light | Rails High Contrast Dark, Rails High Contrast Light |
| **Laravel** | `#FF3024` | Laravel Dark, Laravel Light | Laravel Pastel Dark, Laravel Pastel Light | Laravel High Contrast Dark, Laravel High Contrast Light |
| **Symfony** | `#79879B` | Symfony Dark, Symfony Light | Symfony Pastel Dark, Symfony Pastel Light | Symfony High Contrast Dark, Symfony High Contrast Light |
| **Spring** | `#6CB13E` | Spring Dark, Spring Light | Spring Pastel Dark, Spring Pastel Light | Spring High Contrast Dark, Spring High Contrast Light |
| **NestJS** | `#E65173` | NestJS Dark, NestJS Light | NestJS Pastel Dark, NestJS Pastel Light | NestJS High Contrast Dark, NestJS High Contrast Light |
| **ASP.NET Core** | `#8C73E3` | ASP.NET Core Dark, ASP.NET Core Light | ASP.NET Core Pastel Dark, ASP.NET Core Pastel Light | ASP.NET Core High Contrast Dark, ASP.NET Core High Contrast Light |

Light and Pastel Light variants use a darker accent (for example Django
`#308263`, Spring `#4E802D` and FastAPI `#008578`) to keep enough contrast on a
light background.

### Choosing a variant

| Variant | Background | Best for |
| ------- | ---------- | -------- |
| **Classic** | `#1E1E1E` / `#FFFFFF` | The usual VS Code background with your framework's color, at full saturation in the dark themes. |
| **Pastel** | Tinted neutrals (`#1D2325` / `#F9FCFD`) | Long sessions. Token colors are softer on average and the background is slightly tinted, which is easier on tired eyes. |
| **High Contrast** | `#000000` / `#FFFFFF` | Bright rooms, projectors and readers who need more contrast. Registered as `hc-black` / `hc-light`, with borders on every control. |

## Install

From the Marketplace, search `Backend Themes` in the Extensions
view (`Ctrl+Shift+X` / `Cmd+Shift+X`) and click Install.

From Quick Open, press `Ctrl+P` / `Cmd+P` and run:

```
ext install StraightRight.backend-themes
```

From the command line:

```bash
code --install-extension StraightRight.backend-themes
```

## Pick a theme

1. `Ctrl+K Ctrl+T` (`Cmd+K Cmd+T` on macOS)
2. Type your framework: `django`, `fastapi`, `rails`, `laravel`, `symfony`, `spring`, `nestjs`, `asp`
3. Use the arrow keys to preview each result, then press `Enter`

You can also set the theme in your `settings.json`:

```jsonc
{
  "workbench.colorTheme": "Django Pastel Dark"
}
```

The High Contrast variants are registered as `hc-black` and `hc-light`. To have
VS Code use one when your system's high contrast setting is on, enable
`window.autoDetectHighContrast` and select the theme in
`workbench.preferredHighContrastColorTheme` (dark) or
`workbench.preferredHighContrastLightColorTheme` (light).

## Accessibility

The palettes were designed around the following rules:

- Syntax token colors remain distinguishable from one another with normal,
  protanopic and deuteranopic vision. A red-green color-blind reader can still
  tell keywords from strings.
- Light themes keep a perceptual lightness of at least L\* 28 (18 for High
  Contrast), so token colors don't fade into near-black.
- High Contrast variants meet the WCAG AAA ratio of 7:1. They also style every
  border, focus ring and control outline that the `hc-*` base themes expect.

## Settings

Comments are italic by default. To turn this off, add the following to your
settings:

```jsonc
{
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      { "scope": "comment", "settings": { "fontStyle": "" } }
    ]
  }
}
```

You can also change a single color without forking the theme. Scope the
customization to the theme name:

```jsonc
{
  "workbench.colorCustomizations": {
    "[Laravel Dark]": {
      "editor.background": "#191919"
    }
  }
}
```

## Development

The themes are plain JSON files, so there is no build step.

```bash
git clone https://github.com/StraightRight/backend-themes backend-themes
code backend-themes
```

Press `F5` to launch the Extension Development Host, then `Ctrl+K Ctrl+T` in the
new window to try your changes. Edits to any file in `themes/` apply live.

To package a `.vsix` locally:

```bash
npx @vscode/vsce package
```

## Contributing

Issues and pull requests are welcome, especially for:

- Contrast or color-blindness regressions you spot in practice
- Workbench colors that a theme hasn't styled yet
- New frameworks worth adding

If you change a color, please keep the accessibility rules above and list the
variants you checked in the PR.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

Released under the [MIT License](LICENSE).

<p align="center">
  If you like these themes, a
  <a href="https://marketplace.visualstudio.com/items?itemName=StraightRight.backend-themes&ssr=false#review-details">review on the Marketplace</a>
  helps other people find them.
</p>
