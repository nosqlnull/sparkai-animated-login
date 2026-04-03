<div align="center">

# SparkAi Animated Login

一款 Vue 3 动画角色登录页组件：四个卡通角色随鼠标、输入聚焦、密码显隐与登录错误做出反应。纯 CSS 造型与 Vue 响应式驱动，无额外动画库。

<p align="center">
  简体中文 |
  <a href="../../README.md">English</a> |
  <a href="./README.zh_TW.md">繁體中文</a>
</p>

<p align="center">
  <a href="../../LICENSE">
    <img src="https://img.shields.io/github/license/nosqlnull/sparkai-animated-login?color=brightgreen" alt="License AGPL-3.0">
  </a>
  <a href="https://github.com/nosqlnull/sparkai-animated-login/releases/latest">
    <img src="https://img.shields.io/github/v/release/nosqlnull/sparkai-animated-login?color=brightgreen&include_prereleases" alt="Release">
  </a>
</p>

<p align="center">
  <a href="https://github.com/nosqlnull/sparkai-animated-login"><strong>开源地址</strong></a>
  &nbsp;•&nbsp;
  <a href="https://ai.sparkaigf.com/"><strong>演示预览</strong></a>
</p>

<p align="center">
  <a href="#readme-quick-start">快速开始</a> •
  <a href="#readme-features">特性</a> •
  <a href="#readme-component-api">组件 API</a> •
  <a href="#readme-tech-stack">技术栈</a> •
  <a href="#readme-license">许可证</a> •
  <a href="#readme-star-history">星标趋势</a>
</p>

<!-- 锚点与英文 README 统一为 readme-*，避免 GitHub 对中文标题生成不稳定 id。 -->
</div>

<h2 id="readme-quick-start">快速开始</h2>

```bash
# 克隆仓库
git clone https://github.com/nosqlnull/sparkai-animated-login.git
cd sparkai-animated-login

# 安装依赖
pnpm install

# 启动开发服务器
pnpm dev
```

浏览器访问 `http://localhost:5173`。

**快速链接：** [开源地址](https://github.com/nosqlnull/sparkai-animated-login) · [演示预览](https://ai.sparkaigf.com/)

<h2 id="readme-features">特性</h2>

- **4 个动画角色** — 紫色（像素墨镜）、黑色（腮红）、橙色（弹性形变）、黄色
- **鼠标跟踪** — 眼睛、身体倾斜、墨镜角度跟随 Cursor
- **输入聚焦** — 聚焦邮箱时看向表单；聚焦密码时遮眼
- **密码显示** — 明文时紫色角色会间歇偷看
- **登录错误** — 全员紧张表情（嘴、眼、形体变化）
- **眨眼** — 每个角色独立随机间隔
- **可配置** — 颜色、尺寸、灵敏度、时长等均可通过 props 调整
- **国际化** — 内置中文 / 英文界面
- **零动画依赖** — 纯 CSS 图形，无 SVG 资源与动画库

<h2 id="readme-component-api">组件 API</h2>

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

| Prop | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `config` | `CharacterConfig` | `{}` | 配置对象（见下表） |
| `focusedField` | `'none' \| 'email' \| 'password' \| 'other'` | `'none'` | 当前聚焦的字段 |
| `isPasswordVisible` | `boolean` | `false` | 密码是否明文显示 |
| `passwordLength` | `number` | `0` | 已输入密码长度 |
| `isLoginError` | `boolean` | `false` | 是否展示错误状态 |
| `isTyping` | `boolean` | `false` | 是否正在输入 |

### CharacterConfig

| 属性 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `scale` | `number` | `0.88` | 整体缩放 |
| `mouseSensitivityX` | `number` | `20` | 鼠标 X 灵敏度（越小越灵敏） |
| `mouseSensitivityY` | `number` | `30` | 鼠标 Y 灵敏度 |
| `bodySkewSensitivity` | `number` | `120` | 身体倾斜灵敏度 |
| `pupilFollowFactor` | `number` | `0.35` | 眼珠跟随系数 |
| `blinkMinInterval` | `number` | `2500` | 最短眨眼间隔（毫秒） |
| `blinkRandomRange` | `number` | `3500` | 眨眼随机范围（毫秒） |
| `blinkDuration` | `number` | `140` | 单次眨眼时长（毫秒） |
| `transitionDuration` | `number` | `0.7` | CSS 过渡时长（秒） |
| `purpleColor` | `string` | `'#6C3FF5'` | 紫色角色 |
| `blackColor` | `string` | `'#171717'` | 黑色角色 |
| `orangeColor` | `string` | `'#FF8433'` | 橙色角色 |
| `yellowColor` | `string` | `'#E6CA0A'` | 黄色角色 |
| `errorRecoverDelay` | `number` | `2000` | 错误状态自动恢复延迟（毫秒） |
| `peekMinInterval` | `number` | `2000` | 紫色偷看最短间隔（毫秒） |
| `peekRandomRange` | `number` | `3000` | 偷看随机范围（毫秒） |

<h2 id="readme-tech-stack">技术栈</h2>

- Vue 3 + Composition API
- TypeScript
- Vite
- vue-i18n

<h2 id="readme-license">许可证</h2>

本项目采用 [GNU Affero 通用公共许可证 v3.0 (AGPLv3)](../../LICENSE) 授权。

如果您所在的组织政策不允许使用 AGPLv3 许可的软件，或您希望规避 AGPLv3 的开源义务，请发送邮件至：[evenkepler@gmail.com](mailto:evenkepler@gmail.com)

<h2 id="readme-star-history">星标趋势</h2>

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=nosqlnull/sparkai-animated-login&type=Date)](https://star-history.com/#nosqlnull/sparkai-animated-login&Date)

</div>
