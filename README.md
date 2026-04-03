<div align="center">

# SparkAi Animated Login

A Vue 3 animated login page — four colorful characters react to mouse movement, focus, password visibility, and login errors. Pure CSS + Vue reactivity, no animation libraries.

<p align="center">
  <a href="./docs/i18n/README.zh_CN.md">简体中文</a> |
  <a href="./docs/i18n/README.zh_TW.md">繁體中文</a> |
  English
</p>

<p align="center">
  <a href="./LICENSE">
    <img src="https://img.shields.io/github/license/nosqlnull/sparkai-animated-login?color=brightgreen" alt="License AGPL-3.0">
  </a>
  <a href="https://github.com/nosqlnull/sparkai-animated-login/releases/latest">
    <img src="https://img.shields.io/github/v/release/nosqlnull/sparkai-animated-login?color=brightgreen&include_prereleases" alt="Release">
  </a>
</p>

<p align="center">
  <a href="https://github.com/nosqlnull/sparkai-animated-login"><strong>开源地址 · Repository</strong></a>
  &nbsp;•&nbsp;
  <a href="https://ai.sparkaigf.com/"><strong>演示预览 · Live demo</strong></a>
</p>

<p align="center">
  <a href="#readme-quick-start">Quick Start</a> •
  <a href="#readme-features">Features</a> •
  <a href="#readme-component-api">Component API</a> •
  <a href="#readme-tech-stack">Tech Stack</a> •
  <a href="#readme-license">License</a> •
  <a href="#readme-star-history">Star History</a>
</p>

<!-- TOC anchors: stable ids readme-* (language-neutral) for reliable jumps on GitHub. -->
</div>

<h2 id="readme-quick-start">Quick Start</h2>

```bash
# Clone the repository
git clone https://github.com/nosqlnull/sparkai-animated-login.git
cd sparkai-animated-login

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

Open `http://localhost:5173` in your browser.

**Quick links:** [开源地址 / Repository](https://github.com/nosqlnull/sparkai-animated-login) · [演示预览 / Demo](https://ai.sparkaigf.com/)

<h2 id="readme-features">Features</h2>

- **4 Animated Characters** — Purple (with pixel sunglasses), Black (with blush), Orange (squash & stretch), Yellow
- **Mouse Tracking** — All characters follow your cursor with eyes, body skew, and sunglasses tilt
- **Input Focus Reactions** — Characters tilt toward the form when you focus on email; cover eyes when password is focused
- **Password Reveal** — Purple character peeks periodically when password is visible
- **Login Error State** — All characters show distressed expressions (sad mouths, worried eyes, shape distortion)
- **Blinking** — Randomized natural blink intervals per character
- **Configurable** — Colors, sizes, sensitivity, timing — all adjustable via props
- **i18n** — Built-in Chinese / English dual language support
- **Zero Dependencies** — Pure CSS shapes, no SVG files or animation libraries

<h2 id="readme-component-api">Component API</h2>

```vue
<AnimatedCharacters
  :config="characterConfig"
  :focused-field="focusedField"
  :is-password-visible="showPassword"
  :password-length="password.length"
  :is-login-error="isLoginError"
  :is-typing="isTyping"
/>
```

### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `config` | `CharacterConfig` | `{}` | Configuration object (see below) |
| `focusedField` | `'none' \| 'email' \| 'password' \| 'other'` | `'none'` | Currently focused input field |
| `isPasswordVisible` | `boolean` | `false` | Whether password is shown as plain text |
| `passwordLength` | `number` | `0` | Current password input length |
| `isLoginError` | `boolean` | `false` | Whether to show error state |
| `isTyping` | `boolean` | `false` | Whether user is actively typing |

### CharacterConfig

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `scale` | `number` | `0.88` | Overall scale factor |
| `mouseSensitivityX` | `number` | `20` | X-axis mouse sensitivity (lower = more sensitive) |
| `mouseSensitivityY` | `number` | `30` | Y-axis mouse sensitivity |
| `bodySkewSensitivity` | `number` | `120` | Body tilt sensitivity |
| `pupilFollowFactor` | `number` | `0.35` | How much pupils follow the cursor |
| `blinkMinInterval` | `number` | `2500` | Minimum blink interval (ms) |
| `blinkRandomRange` | `number` | `3500` | Random blink range (ms) |
| `blinkDuration` | `number` | `140` | Blink duration (ms) |
| `transitionDuration` | `number` | `0.7` | CSS transition duration (seconds) |
| `purpleColor` | `string` | `'#6C3FF5'` | Purple character color |
| `blackColor` | `string` | `'#171717'` | Black character color |
| `orangeColor` | `string` | `'#FF8433'` | Orange character color |
| `yellowColor` | `string` | `'#E6CA0A'` | Yellow character color |
| `errorRecoverDelay` | `number` | `2000` | Error state auto-recover delay (ms) |
| `peekMinInterval` | `number` | `2000` | Purple peek min interval (ms) |
| `peekRandomRange` | `number` | `3000` | Purple peek random range (ms) |

<h2 id="readme-tech-stack">Tech Stack</h2>

- Vue 3 + Composition API
- TypeScript
- Vite
- vue-i18n

<h2 id="readme-license">License</h2>

This project is licensed under the [GNU Affero General Public License v3.0 (AGPLv3)](./LICENSE).

If your organization’s policy does not permit the use of AGPLv3-licensed software, or you wish to avoid AGPLv3 open-source obligations, please contact: [evenkepler@gmail.com](mailto:evenkepler@gmail.com)

<h2 id="readme-star-history">Star History</h2>

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=nosqlnull/sparkai-animated-login&type=Date)](https://star-history.com/#nosqlnull/sparkai-animated-login&Date)

</div>
