<script setup lang="ts">
import { ref, watch, computed } from 'vue'
import AnimatedCharacters from './components/AnimatedCharacters.vue'
import type { CharacterConfig } from './components/AnimatedCharacters.vue'
import zhCN from './i18n/zh-CN'
import enUS from './i18n/en-US'
import i18n from './i18n'

type AppLang = 'zh-CN' | 'en-US'

/**
 * 本页不依赖 useI18n 的响应式（部分环境下 locale/t 不触发重渲染）。
 * 使用本地 lang + 字典，保证切换必定更新界面；同时同步 vue-i18n 供其它处一致。
 */
const lang = ref<AppLang>('zh-CN')

const dict = computed(() => (lang.value === 'zh-CN' ? zhCN : enUS))

function t(key: string): string {
  const row = dict.value as Record<string, string>
  return row[key] ?? key
}

const langLabel = computed(() => (lang.value === 'zh-CN' ? 'English' : '中文'))

function toggleLocale() {
  lang.value = lang.value === 'zh-CN' ? 'en-US' : 'zh-CN'
  ;(i18n.global.locale as { value: string }).value = lang.value
}

const email = ref('')
const password = ref('')
const rememberMe = ref(false)
const showPassword = ref(false)
const focusedField = ref<'none' | 'email' | 'password' | 'other'>('none')
const isLoginError = ref(false)
const isTyping = ref(false)
const showLicenseModal = ref(false)

/** 欢迎回来标题上方的横幅（空邮箱/空密码、或邮箱格式正确时的登录失败） */
const formBanner = ref('')
/** 邮箱格式错误：输入框警示 */
const emailFormatInvalid = ref(false)
let errorTimer: number | null = null

const GITHUB_URL = 'https://github.com/nosqlnull/sparkai-animated-login.git'
const DEMO_URL = 'https://ai.sparkaigf.com/'

const characterConfig: CharacterConfig = {
  scale: 0.88,
  mouseSensitivityX: 20,
  mouseSensitivityY: 30,
  pupilFollowFactor: 0.35,
}

function onEmailFocus() { focusedField.value = 'email'; isTyping.value = true }
function onEmailBlur() { focusedField.value = 'none'; isTyping.value = false }
function onPasswordFocus() { focusedField.value = 'password'; isTyping.value = true }
function onPasswordBlur() { focusedField.value = 'none'; isTyping.value = false }

function togglePassword() { showPassword.value = !showPassword.value }

function isValidEmail(v: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v)
}

function clearFormErrors() {
  formBanner.value = ''
  emailFormatInvalid.value = false
}

function handleLogin() {
  clearFormErrors()

  if (!email.value.trim() || !password.value) {
    formBanner.value = t('loginFailEmpty')
    triggerError()
    return
  }
  if (!isValidEmail(email.value)) {
    emailFormatInvalid.value = true
    triggerError()
    return
  }
  formBanner.value = t('loginFailCheck')
  triggerError()
}

function triggerError() {
  isLoginError.value = true
  if (errorTimer) window.clearTimeout(errorTimer)
  errorTimer = window.setTimeout(() => { isLoginError.value = false }, 2200)
}

watch([email, password], () => {
  clearFormErrors()
  if (isLoginError.value) {
    isLoginError.value = false
    if (errorTimer) { window.clearTimeout(errorTimer); errorTimer = null }
  }
})
</script>

<template>
  <div class="login-page">
    <div class="login-shell">
      <section class="left-panel">
        <AnimatedCharacters
          :config="characterConfig"
          :focused-field="focusedField"
          :is-password-visible="showPassword"
          :password-length="password.length"
          :is-login-error="isLoginError"
          :is-typing="isTyping"
        />
      </section>

      <section class="right-panel">
        <div class="form-card">
          <button class="close-btn" type="button" aria-label="close">
            <svg width="14" height="14" viewBox="0 0 14 14" fill="none"><path d="M1 1l12 12M13 1L1 13" stroke="currentColor" stroke-width="1.8" stroke-linecap="round"/></svg>
          </button>

          <button class="lang-btn" type="button" @click.stop.prevent="toggleLocale">
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
            {{ langLabel }}
          </button>

          <div class="form-center" :key="lang">
            <div v-if="formBanner" class="form-banner" role="alert">
              {{ formBanner }}
            </div>

            <h1>{{ t('welcomeBack') }}</h1>
            <p class="subtitle">{{ t('enterDetails') }}</p>

            <label class="field-label">{{ t('email') }}</label>
            <div
              class="input-wrap"
              :class="{
                focused: focusedField === 'email',
                'input-error': emailFormatInvalid,
              }"
            >
              <input
                v-model="email"
                type="email"
                :placeholder="t('emailPlaceholder')"
                autocomplete="email"
                @focus="onEmailFocus"
                @blur="onEmailBlur"
              />
            </div>
            <p v-if="emailFormatInvalid" class="field-error">{{ t('emailFormatError') }}</p>

            <label class="field-label">{{ t('password') }}</label>
            <div class="input-wrap" :class="{ focused: focusedField === 'password' }">
              <input
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                :placeholder="t('passwordPlaceholder')"
                autocomplete="current-password"
                maxlength="30"
                @focus="onPasswordFocus"
                @blur="onPasswordBlur"
              />
              <button class="eye-btn" type="button" tabindex="-1" @click="togglePassword">
                <svg v-if="!showPassword" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
                <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"/><line x1="1" y1="1" x2="23" y2="23"/></svg>
              </button>
            </div>

            <div class="action-row">
              <label class="checkbox-wrap">
                <input v-model="rememberMe" type="checkbox" />
                <span class="checkmark" :class="{ checked: rememberMe }">
                  <svg v-if="rememberMe" width="10" height="10" viewBox="0 0 10 10"><path d="M2 5l2.5 2.5L8 3" stroke="#fff" stroke-width="1.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/></svg>
                </span>
                <span>{{ t('rememberMe') }}</span>
              </label>
              <a href="javascript:void(0)" class="forgot-link">{{ t('forgotPassword') }}</a>
            </div>

            <button class="login-btn" type="button" @click="handleLogin">{{ t('loginAccount') }}</button>

            <button class="social-btn" type="button">
              <svg width="18" height="18" viewBox="0 0 48 48"><path fill="#EA4335" d="M24 9.5c3.54 0 6.71 1.22 9.21 3.6l6.85-6.85C35.9 2.38 30.47 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.19C12.43 13.72 17.74 9.5 24 9.5z"/><path fill="#4285F4" d="M46.98 24.55c0-1.57-.15-3.09-.38-4.55H24v9.02h12.94c-.58 2.96-2.26 5.48-4.78 7.18l7.73 6c4.51-4.18 7.09-10.36 7.09-17.65z"/><path fill="#FBBC05" d="M10.53 28.59a14.5 14.5 0 0 1 0-9.18l-7.98-6.19a24.01 24.01 0 0 0 0 21.56l7.98-6.19z"/><path fill="#34A853" d="M24 48c6.48 0 11.93-2.13 15.89-5.81l-7.73-6c-2.15 1.45-4.92 2.3-8.16 2.3-6.26 0-11.57-4.22-13.47-9.91l-7.98 6.19C6.51 42.62 14.62 48 24 48z"/></svg>
              {{ t('loginWithGoogle') }}
            </button>

            <button class="social-btn" type="button">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
              {{ t('loginWithPhone') }}
            </button>

            <p class="signup-row">
              {{ t('noAccount') }} <a href="javascript:void(0)" class="signup-link">{{ t('signUp') }}</a>
            </p>
          </div>

          <div class="footer-links">
            <a href="javascript:void(0)" @click.prevent="showLicenseModal = true">{{ t('openSourceLicense') }}</a>
            <span class="dot">·</span>
            <a :href="GITHUB_URL" target="_blank" rel="noopener">{{ t('openSourceRepo') }}</a>
            <span class="dot">·</span>
            <a :href="DEMO_URL" target="_blank" rel="noopener">{{ t('demoPreview') }}</a>
          </div>
        </div>
      </section>
    </div>

    <div class="page-copyright">
      <p>© 2026 <a :href="GITHUB_URL" target="_blank" rel="noopener">SparkAi Animated Login</a>. All Rights Reserved.</p>
      <p class="page-copyright-sub">{{ t('copyrightNotice') }}</p>
    </div>

    <Teleport to="body">
      <div v-if="showLicenseModal" class="modal-mask" @click.self="showLicenseModal = false">
        <div class="modal-container">
          <div class="modal-header-row">
            <div class="modal-header-icon" aria-hidden="true">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#171717" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></svg>
            </div>
            <h2 class="modal-title-inline">{{ t('licenseModalTitle') }}</h2>
          </div>
          <div class="modal-body">
            <div class="modal-section"><h3>{{ t('licensePoint1Title') }}</h3><p>{{ t('licensePoint1Desc') }}</p></div>
            <div class="modal-section"><h3>{{ t('licensePoint2Title') }}</h3><p>{{ t('licensePoint2Desc') }}</p></div>
            <div class="modal-section highlight"><h3>★ {{ t('licensePoint3Title') }}</h3><p>{{ t('licensePoint3Desc') }} <a :href="GITHUB_URL" target="_blank" rel="noopener">{{ GITHUB_URL }}</a></p></div>
          </div>
          <button class="modal-btn" type="button" @click="showLicenseModal = false">{{ t('licenseModalBtn') }}</button>
        </div>
      </div>
    </Teleport>
  </div>
</template>

<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif; -webkit-font-smoothing: antialiased; }
</style>

<style scoped>
.login-page {
  min-height: 100vh;
  background: #0B0B0D;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 24px 24px 16px;
}

.login-shell {
  width: 100%;
  max-width: 1320px;
  height: 800px;
  border-radius: 28px;
  overflow: hidden;
  display: grid;
  grid-template-columns: 1.55fr 1fr;
  background: #e9e9e9;
  box-shadow: 0 20px 80px rgba(0,0,0,0.1);
  flex-shrink: 0;
}

.left-panel {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px 12px 48px;
  overflow: hidden;
}

.right-panel {
  display: flex;
  align-items: stretch;
  padding: 8px 8px 8px 0;
  overflow: hidden;
}
.form-card {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  background: #fff;
  border-radius: 28px;
  padding: 28px 56px 20px;
  position: relative;
  overflow-y: auto;
}
.form-center {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 100%;
}

.form-banner {
  width: 100%;
  max-width: 380px;
  padding: 10px 14px;
  margin-bottom: 10px;
  border-radius: 10px;
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #b91c1c;
  font-size: 12px;
  font-weight: 600;
  line-height: 1.45;
  text-align: center;
}

.close-btn {
  position: absolute; top: 14px; right: 14px;
  width: 30px; height: 30px;
  border: 1px solid #e5e7eb; border-radius: 10px;
  background: #fff;
  display: flex; align-items: center; justify-content: center;
  cursor: pointer; color: #666; transition: background 0.2s; z-index: 2;
}
.close-btn:hover { background: #f3f4f6; }

.lang-btn {
  position: absolute; top: 14px; left: 14px;
  padding: 4px 12px;
  border: 1px solid #e5e7eb; border-radius: 8px;
  background: #fff; font-size: 12px; color: #555;
  cursor: pointer; transition: background 0.2s;
  display: flex; align-items: center; gap: 5px; z-index: 2;
}
.lang-btn:hover { background: #f3f4f6; }

h1 { font-size: 26px; font-weight: 700; color: #1d2231; letter-spacing: -0.2px; text-align: center; margin-top: 4px; }
.subtitle { color: #737373; font-size: 13px; text-align: center; margin: 4px 0 16px; }

.field-label { display: block; width: 100%; max-width: 380px; font-size: 12px; font-weight: 600; color: #111; margin-bottom: 4px; }
.input-wrap {
  width: 100%; max-width: 380px;
  display: flex; align-items: center;
  border: 1px solid #d7d9e0; border-radius: 999px;
  background: #fff; height: 44px; padding: 0 16px;
  margin-bottom: 10px; transition: box-shadow 0.25s, border-color 0.25s;
}
.input-wrap.focused { box-shadow: 0 4px 12px rgba(0,0,0,0.08); border-color: #bbb; }
.input-wrap.input-error { border-color: #e7616f; background: #fffafa; }
.field-error {
  width: 100%; max-width: 380px;
  font-size: 11px; color: #e7616f;
  margin: -6px 0 8px; padding-left: 16px;
}
.input-wrap input { flex: 1; border: none; outline: none; background: transparent; font-size: 13px; color: #1d2231; height: 100%; }
.input-wrap input::placeholder { color: #aaa; }
.eye-btn { background: none; border: none; cursor: pointer; display: flex; align-items: center; justify-content: center; color: #888; padding: 4px; }
.eye-btn:hover { color: #333; }

.action-row { width: 100%; max-width: 380px; display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; font-size: 12px; }
.checkbox-wrap { display: flex; align-items: center; gap: 6px; cursor: pointer; color: #555; font-weight: 500; user-select: none; }
.checkbox-wrap input { display: none; }
.checkmark { width: 16px; height: 16px; border: 1.5px solid #171717; border-radius: 4px; display: flex; align-items: center; justify-content: center; transition: background 0.15s; flex-shrink: 0; }
.checkmark.checked { background: #171717; }
.forgot-link { color: #555; text-decoration: none; font-weight: 600; }
.forgot-link:hover { color: #111; }

.login-btn { width: 100%; max-width: 380px; height: 48px; border: none; border-radius: 999px; background: #171717; color: #fff; font-size: 14px; font-weight: 600; cursor: pointer; transition: background 0.2s; margin-bottom: 10px; }
.login-btn:hover { background: #333; }
.social-btn { width: 100%; max-width: 380px; height: 48px; border: none; border-radius: 999px; background: #f3f3f3; color: #111; font-size: 13px; font-weight: 600; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 8px; transition: background 0.2s; margin-bottom: 8px; }
.social-btn:hover { background: #e8e8e8; }

.signup-row { margin-top: 8px; font-size: 12px; color: #737373; text-align: center; }
.signup-link { color: #5868ff; text-decoration: none; font-weight: 600; }
.signup-link:hover { color: #3a4ae0; }

.footer-links { margin-top: auto; padding-top: 16px; display: flex; align-items: center; gap: 8px; font-size: 12px; flex-shrink: 0; }
.footer-links a { color: #111; text-decoration: none; font-weight: 500; }
.footer-links a:hover { text-decoration: underline; }
.footer-links .dot { color: #ccc; }

.page-copyright {
  margin-top: 16px;
  text-align: center;
  max-width: 700px;
  color: #999999;
}
.page-copyright p { font-size: 11px; color: #999999; line-height: 1.5; }
.page-copyright a { color: #999999; text-decoration: none; font-weight: 600; }
.page-copyright a:hover { color: #b3b3b3; text-decoration: underline; }
.page-copyright-sub {
  /* 固定两行：英文过长时用省略号，避免页脚变高导致主卡片上移 */
  margin-top: 4px;
  font-size: 10px;
  color: #999999;
  line-height: 1.6;
  min-height: calc(1.6em * 2);
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  overflow: hidden;
  text-overflow: ellipsis;
  word-break: break-word;
  overflow-wrap: anywhere;
}

.modal-mask { position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 99999; padding: 24px; }
.modal-container { background: #fff; border-radius: 16px; padding: 28px 28px 24px; max-width: 520px; width: 100%; box-shadow: 0 20px 60px rgba(0,0,0,0.2); text-align: left; }

.modal-header-row {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: flex-start;
  gap: 10px;
  margin-bottom: 18px;
}
.modal-header-icon {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal-title-inline {
  flex: 1;
  min-width: 0;
  font-size: 16px;
  font-weight: 700;
  color: #111;
  line-height: 1.35;
  margin: 0;
  text-align: left;
}

.modal-body { display: flex; flex-direction: column; gap: 16px; }
.modal-section h3 { font-size: 13px; font-weight: 700; color: #111; margin-bottom: 4px; }
.modal-section p { font-size: 12px; color: #555; line-height: 1.7; }
.modal-section a { color: #5868ff; text-decoration: none; word-break: break-all; }
.modal-section a:hover { text-decoration: underline; }
.modal-section.highlight { background: #fef3f3; border: 1px solid #fcd5d5; border-radius: 10px; padding: 12px 14px; }
.modal-section.highlight h3 { color: #c0392b; }
.modal-btn { display: block; width: 100%; margin-top: 20px; height: 44px; border: none; border-radius: 999px; background: #171717; color: #fff; font-size: 14px; font-weight: 600; cursor: pointer; transition: background 0.2s; }
.modal-btn:hover { background: #333; }

@media (max-width: 980px) {
  .login-shell { grid-template-columns: 1fr; height: auto; }
  .left-panel { min-height: 320px; }
  .form-card { padding: 28px 24px 16px; }
}
@media (max-width: 640px) {
  .login-page { padding: 16px 16px 12px; }
  .login-shell { border-radius: 20px; }
  .form-card { padding: 24px 16px 12px; border-radius: 20px; }
  .left-panel { display: none; }
  .modal-title-inline { font-size: 14px; }
}
</style>
