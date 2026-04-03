# SparkAi Animated Login

A Vue 3 animated characters login page component. Four colorful characters react to mouse movement, input focus, password visibility, and login errors — all built with pure CSS + Vue reactivity, zero external animation libraries.

[中文](#中文说明) | [English](#english)

---

## English

### Quick Start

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

### Features

- **4 Animated Characters** — Purple (with pixel sunglasses), Black (with blush), Orange (squash & stretch), Yellow
- **Mouse Tracking** — All characters follow your cursor with eyes, body skew, and sunglasses tilt
- **Input Focus Reactions** — Characters tilt toward the form when you focus on email; cover eyes when password is focused
- **Password Reveal** — Purple character peeks periodically when password is visible
- **Login Error State** — All characters show distressed expressions (sad mouths, worried eyes, shape distortion)
- **Blinking** — Randomized natural blink intervals per character
- **Configurable** — Colors, sizes, sensitivity, timing — all adjustable via props
- **i18n** — Built-in Chinese / English dual language support
- **Zero Dependencies** — Pure CSS shapes, no SVG files or animation libraries

### Component API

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

#### Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `config` | `CharacterConfig` | `{}` | Configuration object (see below) |
| `focusedField` | `'none' \| 'email' \| 'password' \| 'other'` | `'none'` | Currently focused input field |
| `isPasswordVisible` | `boolean` | `false` | Whether password is shown as plain text |
| `passwordLength` | `number` | `0` | Current password input length |
| `isLoginError` | `boolean` | `false` | Whether to show error state |
| `isTyping` | `boolean` | `false` | Whether user is actively typing |

#### CharacterConfig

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

### Tech Stack

- Vue 3 + Composition API
- TypeScript
- Vite
- vue-i18n

### License

AGPL-3.0 — see [LICENSE](./LICENSE) for details.

---

## 中文说明

### 快速开始

```bash
# 克隆仓库
git clone https://github.com/nosqlnull/sparkai-animated-login.git
cd sparkai-animated-login

# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```

打开浏览器访问 `http://localhost:5173`。

### 特性

- **4 个动画角色** — 紫色（像素墨镜）、黑色（腮红）、橙色（弹性形变）、黄色
- **鼠标跟踪** — 所有角色的眼睛、身体倾斜、墨镜角度跟随鼠标移动
- **输入框聚焦反应** — 聚焦邮箱时角色倾斜看向表单；聚焦密码时角色遮眼
- **密码显示** — 密码可见时紫色角色会偷偷瞄一眼
- **登录错误状态** — 所有角色展示紧张表情（悲伤的嘴巴、担心的眼睛、形状扭曲）
- **眨眼** — 每个角色独立的随机自然眨眼
- **可配置** — 颜色、大小、灵敏度、动画时间等均可通过 props 调节
- **国际化** — 内置中文/英文双语支持
- **零依赖** — 纯 CSS 图形，无 SVG 文件或动画库

### 组件 API

参见上方英文部分的 Props 和 CharacterConfig 表格。

### 技术栈

- Vue 3 + Composition API
- TypeScript
- Vite
- vue-i18n

### 许可证

AGPL-3.0 — 详见 [LICENSE](./LICENSE)。
