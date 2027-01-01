# Secure Shell Colors

<p>
  <a href="https://github.com/drylikov/Secure_shell_colors/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/Secure_shell_colors/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript">
    <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E.svg?logo=javascript&logoColor=black" alt="JavaScript: ES6" />
  </a>
</p>

Solarized Dark and Solarized Light color themes for Chrome's [Secure Shell](https://chromewebstore.google.com/detail/iodihamcpbpeioajjeobimgagajmlibd) terminal extension.

## Themes

| File | Theme | Background | Foreground | Cursor |
| --- | --- | --- | --- | --- |
| `dark.js` | Solarized Dark | `#002b36` | `#93a1a1` | `#93a1a1` |
| `light.js` | Solarized Light | `#fdf6e3` | `#586e75` | `#586e75` |

## Usage

1. Open a Secure Shell session in Chrome.
2. Open DevTools (`Ctrl+Shift+J` on Windows/Linux, `Cmd+Option+J` on macOS).
3. Copy the contents of `dark.js` or `light.js`, paste it into the Console, and press **Enter**.

The color preferences are saved immediately via `term_.prefs_.set(...)`.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
