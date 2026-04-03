<div align="center">

# SparkAi Animated Login

一款 Vue 3 動畫角色登入頁元件：四個卡通角色隨滑鼠、輸入焦點、密碼顯示與登入錯誤做出反應。純 CSS 造型與 Vue 響應式驅動，無額外動畫函式庫。

<p align="center">
  <a href="./README.zh_CN.md">简体中文</a> |
  <a href="../../README.md">English</a> |
  繁體中文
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
  <a href="https://github.com/nosqlnull/sparkai-animated-login"><strong>開源地址</strong></a>
  &nbsp;•&nbsp;
  <a href="https://ai.sparkaigf.com/"><strong>演示預覽</strong></a>
</p>

<p align="center">
  <a href="#readme-quick-start">快速開始</a> •
  <a href="#readme-features">特色</a> •
  <a href="#readme-component-api">元件 API</a> •
  <a href="#readme-tech-stack">技術棧</a> •
  <a href="#readme-license">授權條款</a> •
  <a href="#readme-star-history">星標趨勢</a>
</p>

<!-- 錨點與其他語言 README 統一為 readme-*，避免 GitHub 對中文標題生成不穩定 id。 -->
</div>

<h2 id="readme-quick-start">快速開始</h2>

```bash
# 複製儲存庫
git clone https://github.com/nosqlnull/sparkai-animated-login.git
cd sparkai-animated-login

# 安裝相依套件
pnpm install

# 啟動開發伺服器
pnpm dev
```

於瀏覽器開啟 `http://localhost:5173`。

**快速連結：** [開源地址](https://github.com/nosqlnull/sparkai-animated-login) · [演示預覽](https://ai.sparkaigf.com/)

<h2 id="readme-features">特色</h2>

- **4 個動畫角色** — 紫色（像素墨鏡）、黑色（腮紅）、橙色（擠壓拉伸）、黃色
- **滑鼠追蹤** — 眼睛、身體傾斜、墨鏡角度跟隨游標
- **輸入焦點** — 聚焦電子郵件時朝向表單；聚焦密碼時遮眼
- **密碼顯示** — 明文時紫色角色會間歇偷看
- **登入錯誤** — 全員緊張表情（嘴、眼、形體變化）
- **眨眼** — 每個角色獨立隨機間隔
- **可設定** — 顏色、尺寸、靈敏度、時間等皆可透過 props 調整
- **多語系** — 內建中文 / 英文介面
- **零動畫依賴** — 純 CSS 圖形，無 SVG 資源與動畫函式庫

<h2 id="readme-component-api">元件 API</h2>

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

| Prop | 型別 | 預設值 | 說明 |
|------|------|--------|------|
| `config` | `CharacterConfig` | `{}` | 設定物件（見下表） |
| `focusedField` | `'none' \| 'email' \| 'password' \| 'other'` | `'none'` | 目前聚焦欄位 |
| `isPasswordVisible` | `boolean` | `false` | 密碼是否以明文顯示 |
| `passwordLength` | `number` | `0` | 已輸入密碼長度 |
| `isLoginError` | `boolean` | `false` | 是否顯示錯誤狀態 |
| `isTyping` | `boolean` | `false` | 是否正在輸入 |

### CharacterConfig

| 屬性 | 型別 | 預設值 | 說明 |
|------|------|--------|------|
| `scale` | `number` | `0.88` | 整體縮放 |
| `mouseSensitivityX` | `number` | `20` | 滑鼠 X 靈敏度（越小越靈敏） |
| `mouseSensitivityY` | `number` | `30` | 滑鼠 Y 靈敏度 |
| `bodySkewSensitivity` | `number` | `120` | 身體傾斜靈敏度 |
| `pupilFollowFactor` | `number` | `0.35` | 眼珠跟隨係數 |
| `blinkMinInterval` | `number` | `2500` | 最短眨眼間隔（毫秒） |
| `blinkRandomRange` | `number` | `3500` | 眨眼隨機範圍（毫秒） |
| `blinkDuration` | `number` | `140` | 單次眨眼時長（毫秒） |
| `transitionDuration` | `number` | `0.7` | CSS 過渡時長（秒） |
| `purpleColor` | `string` | `'#6C3FF5'` | 紫色角色 |
| `blackColor` | `string` | `'#171717'` | 黑色角色 |
| `orangeColor` | `string` | `'#FF8433'` | 橙色角色 |
| `yellowColor` | `string` | `'#E6CA0A'` | 黃色角色 |
| `errorRecoverDelay` | `number` | `2000` | 錯誤狀態自動恢復延遲（毫秒） |
| `peekMinInterval` | `number` | `2000` | 紫色偷看最短間隔（毫秒） |
| `peekRandomRange` | `number` | `3000` | 偷看隨機範圍（毫秒） |

<h2 id="readme-tech-stack">技術棧</h2>

- Vue 3 + Composition API
- TypeScript
- Vite
- vue-i18n

<h2 id="readme-license">授權條款</h2>

本專案採用 [GNU Affero 通用公眾授權條款 v3.0 (AGPLv3)](../../LICENSE) 授權。

若您所屬組織政策不允許使用 AGPLv3 授權之軟體，或您希望規避 AGPLv3 之開源義務，請寄信至：[evenkepler@gmail.com](mailto:evenkepler@gmail.com)

<h2 id="readme-star-history">星標趨勢</h2>

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=nosqlnull/sparkai-animated-login&type=Date)](https://star-history.com/#nosqlnull/sparkai-animated-login&Date)

</div>
