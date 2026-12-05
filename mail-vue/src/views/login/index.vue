<template>
  <div id="login-box" :style=" background ? 'background: var(--el-bg-color)' : ''">
    <div class="oauth-loading" :class="oauthLoading ? 'loading-show' : 'loading-hide'">
      <loading/>
    </div>
    <div id="background-wrap" v-if="!settingStore.settings.background">
      <div class="x1 cloud"></div>
      <div class="x2 cloud"></div>
      <div class="x3 cloud"></div>
      <div class="x4 cloud"></div>
      <div class="x5 cloud"></div>
    </div>
    <div v-else :style="background"></div>
    <div class="form-wrapper">
      <div class="container">
        <span class="form-eyebrow">{{ show === 'login' ? $t('loginEyebrow') : $t('regEyebrow') }}</span>
        <h1 class="form-title">{{ $t('welcomeTo') }}<br>{{ settingStore.settings.title }}</h1>
        <span class="form-desc" v-if="show === 'login'">{{ $t('loginTitle') }}</span>
        <span class="form-desc" v-else>{{ $t('regTitle') }}</span>
        <div v-show="show === 'login'">
          <label class="field-label">{{ $t('emailAccount') }}</label>
          <el-input :class="!hideLoginDomain ? 'email-input' : ''" v-model="form.email"
                    type="text" :placeholder="hideLoginDomain ? $t('emailAccount') : $t('emailPlaceholder')" autocomplete="off" @keyup.enter="submit">
            <template #append v-if="!hideLoginDomain">
              <div class="domain-picker" @click.stop="openSelect">
                <el-select
                    v-if="show === 'login'"
                    ref="mySelect"
                    v-model="suffix"
                    :placeholder="$t('select')"
                    class="select"
                >
                  <el-option
                      v-for="item in domainList"
                      :key="item"
                      :label="item"
                      :value="item"
                  />
                </el-select>
                <div class="domain-value">
                  <span>{{ suffix }}</span>
                  <Icon class="setting-icon" icon="mingcute:down-small-fill" width="18" height="18"/>
                </div>
              </div>
            </template>
          </el-input>
          <label class="field-label">{{ $t('password') }}</label>
          <el-input v-model="form.password" :placeholder="$t('pwdPlaceholder')" type="password" show-password autocomplete="off" @keyup.enter="submit">
          </el-input>
          <div id="login-turnstile">
            <div v-if="show === 'login' && verifyShow" class="auth-turnstile">
              <div ref="loginTurnstileContainer" :key="turnstileContainerKey"></div>
              <span class="turnstile-error" v-if="botJsError">{{ $t('verifyModuleFailed', {action: $t('loginBtn')}) }}</span>
            </div>
          </div>
          <el-button class="btn" @click="submit" :loading="loginLoading"
          >{{ $t('loginBtn') }}<span class="btn-arrow">→</span>
          </el-button>
          <template v-if="oauthProviders.length">
            <div class="divider"><span>{{ $t('orContinueWith') }}</span></div>
            <div class="oauth-row">
              <el-button v-for="p in oauthProviders" :key="p.key" class="social-btn" @click="oauthLogin(p.key)">
                <el-avatar v-if="p.iconType === 'image'" :src="p.icon" :size="18" style="margin-right: 8px" />
                <Icon v-else :icon="p.icon" width="18" height="18" style="margin-right: 8px" />
                {{ p.label }}
              </el-button>
            </div>
          </template>
        </div>
        <div v-show="show !== 'login'">
          <label class="field-label">{{ $t('emailAccount') }}</label>
          <el-input :class="!hideLoginDomain ? 'email-input' : ''" v-model="registerForm.email" type="text" :placeholder="hideLoginDomain ? $t('emailAccount') : $t('emailPlaceholder')"
                    autocomplete="off" @keyup.enter="submitRegister">
            <template #append v-if="!hideLoginDomain">
              <div class="domain-picker" @click.stop="openSelect">
                <el-select
                    v-if="show !== 'login'"
                    ref="mySelect"
                    v-model="suffix"
                    :placeholder="$t('select')"
                    class="select"
                >
                  <el-option
                      v-for="item in domainList"
                      :key="item"
                      :label="item"
                      :value="item"
                  />
                </el-select>
                <div class="domain-value">
                  <span>{{ suffix }}</span>
                  <Icon class="setting-icon" icon="mingcute:down-small-fill" width="18" height="18"/>
                </div>
              </div>
            </template>
          </el-input>
          <label class="field-label">{{ $t('password') }}</label>
          <el-input v-model="registerForm.password" :placeholder="$t('pwdPlaceholder')" type="password" show-password autocomplete="off" @keyup.enter="submitRegister"/>
          <label class="field-label">{{ $t('confirmPwd') }}</label>
          <el-input v-model="registerForm.confirmPassword" :placeholder="$t('confirmPwd')" type="password" show-password
                    autocomplete="off" @keyup.enter="submitRegister"/>
          <template v-if="settingStore.settings.regKey === 0 || settingStore.settings.regKey === 2">
            <label class="field-label">{{ settingStore.settings.regKey === 0 ? $t('regKey') : $t('regKeyOptional') }}</label>
            <el-input v-model="registerForm.code" :placeholder="settingStore.settings.regKey === 0 ? $t('regKey') : $t('regKeyOptional')"
                      type="text" autocomplete="off" @keyup.enter="submitRegister"/>
          </template>
          <div id="register-turnstile">
            <div v-if="show === 'register' && verifyShow" class="auth-turnstile">
              <div ref="registerTurnstileContainer" :key="turnstileContainerKey"></div>
              <span class="turnstile-error" v-if="botJsError">{{ $t('verifyModuleFailed', {action: $t('regBtn')}) }}</span>
            </div>
          </div>
          <el-button class="btn" @click="submitRegister" :loading="registerLoading"
          >{{ $t('regBtn') }}<span class="btn-arrow">→</span>
          </el-button>
          <template v-if="oauthProviders.length">
            <div class="divider"><span>{{ $t('orContinueWith') }}</span></div>
            <div class="oauth-row">
              <el-button v-for="p in oauthProviders" :key="p.key" class="social-btn" @click="oauthLogin(p.key)">
                <el-avatar v-if="p.iconType === 'image'" :src="p.icon" :size="18" style="margin-right: 8px" />
                <Icon v-else :icon="p.icon" width="18" height="18" style="margin-right: 8px" />
                {{ p.label }}
              </el-button>
            </div>
          </template>
        </div>
        <template v-if="settingStore.settings.register === 0">
          <div class="switch" @click="show = 'register'" v-if="show === 'login'">{{ $t('noAccount') }}
            <span>{{ $t('regSwitch') }}</span></div>
          <div class="switch" @click="show = 'login'" v-else>{{ $t('hasAccount') }} <span>{{ $t('loginSwitch') }}</span>
          </div>
        </template>
        <div class="secure-note">
          <Icon icon="fluent:lock-closed-16-regular" width="14" height="14"/>
          <span>{{ $t('secureNote') }}</span>
        </div>
      </div>
    </div>
    <el-dialog class="bind-dialog" v-model="showBindForm"  title="注册邮箱" >
      <div class="bind-container">
        <el-input :class="!hideLoginDomain ? 'email-input' : ''" v-model="bindForm.email" type="text" :placeholder="$t('emailAccount')" autocomplete="off" @keyup.enter="bind">
          <template #append v-if="!hideLoginDomain">
            <div @click.stop="openSelect">
              <el-select
                  ref="mySelect"
                  v-model="suffix"
                  :placeholder="$t('select')"
                  class="select"
              >
                <el-option
                    v-for="item in domainList"
                    :key="item"
                    :label="item"
                    :value="item"
                />
              </el-select>
              <div>
                <span>{{ suffix }}</span>
                <Icon class="setting-icon" icon="mingcute:down-small-fill" width="20" height="20"/>
              </div>
            </div>
          </template>
        </el-input>
        <el-input v-if="settingStore.settings.regKey === 0" v-model="bindForm.code" :placeholder="$t('regKey')"
                  type="text" autocomplete="off" @keyup.enter="bind"/>
        <el-input v-if="settingStore.settings.regKey === 2" v-model="bindForm.code"
                  :placeholder="$t('regKeyOptional')" type="text" autocomplete="off" @keyup.enter="bind"/>
        <el-button class="btn" type="primary" @click="bind" :loading="bindLoading"
        >绑定
        </el-button>
      </div>
    </el-dialog>
    <a v-show="settingStore.settings.projectLink" class="github" href="https://github.com/maillab/cloud-mail">
      <Icon icon="mingcute:github-line" color="#1890ff" width="20" height="20" />
    </a>
  </div>
</template>

<script setup>
import router from "@/router";
import {useRoute} from "vue-router";
import {computed, nextTick, onBeforeUnmount, reactive, ref, watch} from "vue";
import {login} from "@/request/login.js";
import {register} from "@/request/login.js";
import {websiteConfig} from "@/request/setting.js";
import {isEmail} from "@/utils/verify-utils.js";
import {useSettingStore} from "@/store/setting.js";
import {useAccountStore} from "@/store/account.js";
import {useUserStore} from "@/store/user.js";
import {useUiStore} from "@/store/ui.js";
import {Icon} from "@iconify/vue";
import {cvtR2Url} from "@/utils/convert.js";
import {loginUserInfo} from "@/request/my.js";
import {permsToRouter} from "@/perm/perm.js";
import {useI18n} from "vue-i18n";
import {oauthBindUser, oauthLinuxDoLogin, oauthGithubLogin, oauthGoogleLogin} from "@/request/ouath.js";
import {reloadTurnstileScript} from "@/utils/turnstile-script.js";
import loading from "@/components/loading/index.vue";

const {t} = useI18n();
const accountStore = useAccountStore();
const userStore = useUserStore();
const uiStore = useUiStore();
const settingStore = useSettingStore();
const route = useRoute();
const loginLoading = ref(false)
const bindLoading = ref(false)
const oauthLoading = ref(false);
const showBindForm = ref(false);
const show = ref('login')

const oauthKeys = ['linuxdo', 'github', 'google']

const oauthProvider = computed(() => {
  const fromState = route.query.state
  if (oauthKeys.includes(fromState)) return fromState
  const fromStore = sessionStorage.getItem('oauthProvider')
  return oauthKeys.includes(fromStore) ? fromStore : null
})

const oauthProviders = computed(() => {
  const allProviders = [
    { key: 'google', label: 'Google', icon: 'devicon:google', iconType: 'iconify' },
    { key: 'github', label: 'GitHub', icon: 'codicon:github-inverted', iconType: 'iconify' },
    { key: 'linuxdo', label: 'LinuxDo', icon: '/image/linuxdo.webp', iconType: 'image' },
  ]
  return allProviders.filter(p => settingStore.settings[p.key + 'Switch'] === 0)
})

const bindForm = reactive({
  email: '',
  oauthUserId: '',
  code: ''
})

const form = reactive({
  email: '',
  password: '',

});
const mySelect = ref()
const suffix = ref('')
const registerForm = reactive({
  email: '',
  password: '',
  confirmPassword: '',
  code: null
})
const domainList = settingStore.domainList;
const registerLoading = ref(false)
suffix.value = domainList[0]
const verifyShow = ref(false)
let verifyToken = ''
let turnstileId = null
const botJsError = ref(false)
let turnstileLoading = false
const loginTurnstileContainer = ref(null)
const registerTurnstileContainer = ref(null)
const turnstileContainer = computed(() => show.value === 'login' ? loginTurnstileContainer.value : registerTurnstileContainer.value)
const turnstileContainerKey = ref(0)

function clearTurnstile() {
  if (turnstileId !== null) window.turnstile?.remove(turnstileId)
  turnstileId = null
  verifyShow.value = false
  botJsError.value = false
  verifyToken = ''
}

watch(show, clearTurnstile)
onBeforeUnmount(clearTurnstile)

function renderTurnstile(api, container) {
  turnstileId = api.render(container, {
    sitekey: settingStore.settings.siteKey,
    size: 'flexible',
    callback: (token) => {
      if (turnstileContainer.value !== container) return
      verifyToken = token
      botJsError.value = false
    },
    'expired-callback': () => {
      if (turnstileContainer.value === container) verifyToken = ''
    },
    'error-callback': () => {
      if (turnstileContainer.value !== container) return true
      verifyToken = ''
      botJsError.value = true
      return true
    }
  })
}

async function showTurnstile() {
  if (turnstileLoading) return
  verifyToken = ''
  botJsError.value = false
  verifyShow.value = true
  turnstileLoading = true
  await nextTick()
  let container = turnstileContainer.value
  try {
    if (!container) return
    if (turnstileId !== null) {
      window.turnstile.reset(turnstileId)
    } else {
      renderTurnstile(window.turnstile, container)
    }
  } catch (error) {
    if (turnstileContainer.value !== container) return
    turnstileId = null
    turnstileContainerKey.value++
    await nextTick()
    container = turnstileContainer.value
    try {
      if (!container) return
      const api = await reloadTurnstileScript()
      if (turnstileContainer.value === container) renderTurnstile(api, container)
    } catch (error) {
      if (turnstileContainer.value === container) botJsError.value = true
      console.warn('Turnstile recovery failed', error)
    }
  } finally {
    turnstileLoading = false
  }
}

function needsTurnstile(mode, open) {
  if (verifyToken || (mode !== 0 && !(mode === 2 && open))) return false
  if (!verifyShow.value || botJsError.value) showTurnstile()
  else if (!turnstileLoading) ElMessage({message: t('botVerifyMsg'), type: 'error', plain: true})
  return true
}

const loginOpacity = computed(() => {
  const opacity = settingStore.settings.loginOpacity
  return uiStore.dark ? `rgba(0, 0, 0, ${opacity})` : `rgba(255, 255, 255, ${opacity})`
})

const hideLoginDomain = computed(() => settingStore.settings.loginDomain === 1)

const background = computed(() => {

  return settingStore.settings.background ? {
    'background-image': `url(${cvtR2Url(settingStore.settings.background)})`,
    'background-repeat': 'no-repeat',
    'background-size': 'cover',
    'background-position': 'left center'
  } : ''
})

const openSelect = () => {
  mySelect.value.toggleMenu()
}

const getFullEmail = (email) => {
  return hideLoginDomain.value ? email : email + suffix.value
}

const getEmailName = (email) => {
  return email.split('@')[0]
}

function oauthLogin(provider) {
  const clientId = settingStore.settings[provider + 'ClientId']
  const redirectUri = encodeURIComponent(window.location.origin + '/login')
  sessionStorage.setItem('oauthProvider', provider)
  const authorizeUrls = {
    linuxdo: `https://connect.linux.do/oauth2/authorize?client_id=${clientId}&redirect_uri=${redirectUri}&response_type=code&scope=openid+profile+email&state=${provider}`,
    github: `https://github.com/login/oauth/authorize?client_id=${clientId}&redirect_uri=${redirectUri}&scope=user:email&state=${provider}`,
    google: `https://accounts.google.com/o/oauth2/v2/auth?client_id=${clientId}&redirect_uri=${redirectUri}&response_type=code&scope=openid+profile+email&state=${provider}`,
  }
  window.location.href = authorizeUrls[provider]
}

const loginFns = {
  linuxdo: oauthLinuxDoLogin,
  github: oauthGithubLogin,
  google: oauthGoogleLogin,
}

oauthGetUser();

async function oauthGetUser() {

  const params = new URLSearchParams(window.location.search)
  const code = params.get('code')
  if (!code || !oauthProvider.value) return

  const provider = oauthProvider.value
  oauthLoading.value = true
  sessionStorage.removeItem('oauthProvider')
  window.history.replaceState({}, '', window.location.origin + window.location.pathname)

  loginFns[provider](code, window.location.origin + '/login').then(data => {

    bindForm.oauthUserId = data.userInfo.oauthUserId;

    if (!data.token) {
      showBindForm.value = true
      oauthLoading.value = false
      ElMessage({
        message: '请注册绑定一个邮箱',
        type: 'warning',
        duration: 4000,
        plain: true,
      })
      return;
    }

    saveToken(data.token);
  }).catch(() => {
    oauthLoading.value = false
  })
}

function bind() {

  if (bindLoading.value) return

  if (!bindForm.email) {
    ElMessage({
      message: t('emptyEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }


  if (getEmailName(bindForm.email).length < settingStore.settings.minEmailPrefix) {
    ElMessage({
      message: t('minEmailPrefix', {msg: settingStore.settings.minEmailPrefix}),
      type: 'error',
      plain: true,
    })
    return
  }

  let email = getFullEmail(bindForm.email);


  if (!isEmail(email)) {
    ElMessage({
      message: t('notEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (settingStore.settings.regKey === 0) {

    if (!bindForm.code) {

      ElMessage({
        message: t('emptyRegKeyMsg'),
        type: 'error',
        plain: true,
      })
      return
    }

  }

  const form = {email, oauthUserId: bindForm.oauthUserId, code: bindForm.code}

  bindLoading.value = true
  oauthBindUser(form).then(data => {
    saveToken(data.token)
  }).catch(() => {
    bindLoading.value = false
  })
}

const submit = () => {

  if (loginLoading.value) return

  if (!form.email) {
    ElMessage({
      message: t('emptyEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  let email = getFullEmail(form.email);

  if (!isEmail(email)) {
    ElMessage({
      message: t('notEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (!form.password) {
    ElMessage({
      message: t('emptyPwdMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  const {loginVerify, loginVerifyOpen} = settingStore.settings
  if (needsTurnstile(loginVerify, loginVerifyOpen)) return

  const token = verifyToken
  loginLoading.value = true
  login(email, form.password, token).then(data => saveToken(data.token)).catch(res => {
    if (res.code === 400) settingStore.settings.loginVerifyOpen = true
    if (show.value === 'login' && (token || res.code === 400)) showTurnstile()
  }).finally(() => {
    loginLoading.value = false
  })
}

async function saveToken(token) {
  localStorage.setItem('token', token)
  refreshWebsiteConfig()
  const user = await loginUserInfo();
  accountStore.currentAccountId = user.account.accountId;
  accountStore.currentAccount = user.account;
  userStore.user = user;
  const routers = permsToRouter(user.permKeys);
  routers.forEach(routerData => {
    router.addRoute('layout', routerData);
  });
  await router.replace({name: 'layout'})
  uiStore.showNotice()
  oauthLoading.value = false;
  bindLoading.value = false;
}

function refreshWebsiteConfig() {
  websiteConfig().then(setting => {
    settingStore.settings = setting
    settingStore.domainList = setting.domainList
    if (!suffix.value && setting.domainList.length > 0) {
      suffix.value = setting.domainList[0]
    }
    document.title = setting.title
  }).catch(e => {
    console.error(e)
  })
}


function submitRegister() {

  if (registerLoading.value) return

  if (!registerForm.email) {
    ElMessage({
      message: t('emptyEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  console.log(registerForm.email)

  if (getEmailName(registerForm.email).length < settingStore.settings.minEmailPrefix) {
    ElMessage({
      message: t('minEmailPrefix', {msg: settingStore.settings.minEmailPrefix}),
      type: 'error',
      plain: true,
    })
    return
  }

  const email = getFullEmail(registerForm.email);

  if (!isEmail(email)) {
    ElMessage({
      message: t('notEmailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (!registerForm.password) {
    ElMessage({
      message: t('emptyPwdMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (registerForm.password.length < 6) {
    ElMessage({
      message: t('pwdLengthMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (registerForm.password !== registerForm.confirmPassword) {

    ElMessage({
      message: t('confirmPwdFailMsg'),
      type: 'error',
      plain: true,
    })
    return
  }

  if (settingStore.settings.regKey === 0) {

    if (!registerForm.code) {

      ElMessage({
        message: t('emptyRegKeyMsg'),
        type: 'error',
        plain: true,
      })
      return
    }

  }

  const {registerVerify, regVerifyOpen} = settingStore.settings
  if (needsTurnstile(registerVerify, regVerifyOpen)) return

  registerLoading.value = true

  const form = {
    email,
    password: registerForm.password,
    token: verifyToken,
    code: registerForm.code
  }

  register(form).then(({regVerifyOpen}) => {
    show.value = 'login'
    registerForm.email = ''
    registerForm.password = ''
    registerForm.confirmPassword = ''
    registerForm.code = ''
    registerLoading.value = false
    settingStore.settings.regVerifyOpen = regVerifyOpen
    ElMessage({
      message: t('regSuccessMsg'),
      type: 'success',
      plain: true,
    })
  }).catch(res => {

    registerLoading.value = false

    if (res.code === 400) settingStore.settings.regVerifyOpen = true
    if (show.value === 'register' && (form.token || res.code === 400)) showTurnstile()
  });
}

</script>


<style>
.el-select-dropdown__item {
  padding: 0 15px;
}

.no-autofill-pwd {
  .el-input__inner {
    -webkit-text-security: disc !important;
  }
}
</style>

<style lang="scss" scoped>

/* Bố cục theo Figma "G1 · Đăng ký tài khoản · 1728": thẻ trắng nổi bên phải, giữ ảnh nền */
.form-wrapper {
  --hv-gold: #b8862e;
  --hv-gold-light: #d4a54a;
  --hv-green: #0f5e55;
  --hv-ink: #13201e;
  --hv-text: #16201f;
  --hv-label: #4a5755;
  --hv-muted: #5e6866;
  --hv-hint: #8a9391;
  --hv-line: #e4dfd5;
  --hv-card: #ffffff;
  --hv-field: #ffffff;

  position: fixed;
  inset: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 32px clamp(24px, 5.6vw, 96px);
  overflow-y: auto;
  @media (max-width: 767px) {
    justify-content: center;
    padding: 24px 16px;
  }
}

:global(.dark) .form-wrapper {
  --hv-ink: #f3f1ec;
  --hv-text: #ece9e3;
  --hv-label: #c9c6bf;
  --hv-muted: #a9a59d;
  --hv-hint: #8d8a83;
  --hv-line: #3a3833;
  --hv-card: #1c1c1b;
  --hv-field: #232321;
  --hv-green: #4fb3a5;
}

.container {
  background: var(--hv-card);
  color: var(--hv-text);
  width: 540px;
  max-width: 100%;
  margin: auto 0;
  padding: 44px 48px 36px;
  border-radius: 28px;
  box-shadow: 0 30px 80px rgba(0, 0, 0, 0.22);
  display: flex;
  flex-direction: column;
  @media (max-width: 1024px) {
    width: 460px;
    padding: 36px 36px 30px;
  }
  @media (max-width: 767px) {
    width: 100%;
    padding: 28px 22px 24px;
    border-radius: 22px;
  }

  .form-eyebrow {
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--hv-gold);
  }

  .form-title {
    margin: 14px 0 0;
    font-family: 'Playfair Display', Georgia, 'Times New Roman', serif;
    font-weight: 400;
    font-size: 36px;
    line-height: 42px;
    color: var(--hv-ink);
    @media (max-width: 767px) {
      font-size: 28px;
      line-height: 34px;
    }
  }

  .form-desc {
    margin: 12px 0 26px;
    font-size: 14px;
    color: var(--hv-muted);
  }

  .field-label {
    display: block;
    margin-bottom: 8px;
    font-size: 13px;
    font-weight: 500;
    color: var(--hv-label);
  }

  .el-input {
    height: 52px;
    width: 100%;
    margin-bottom: 18px;
    font-size: 15px;

    :deep(.el-input__wrapper) {
      border-radius: 12px;
      padding: 0 16px;
      background: var(--hv-field);
      box-shadow: 0 0 0 1px var(--hv-line) inset;
      transition: box-shadow .15s ease;
    }

    :deep(.el-input__wrapper.is-focus) {
      box-shadow: 0 0 0 1.5px var(--hv-green) inset;
    }

    :deep(.el-input__inner) {
      height: 50px;
      color: var(--hv-text);
    }

    :deep(.el-input__inner::placeholder) {
      color: var(--hv-hint);
    }
  }

  .email-input {
    :deep(.el-input__wrapper) {
      border-radius: 12px 0 0 12px;
    }

    :deep(.el-input-group__append) {
      padding: 0 12px 0 14px !important;
      border-radius: 0 12px 12px 0;
      background: var(--hv-field);
      box-shadow: 1px 0 0 0 var(--hv-line) inset, 0 1px 0 0 var(--hv-line) inset,
      0 -1px 0 0 var(--hv-line) inset, -1px 0 0 0 var(--hv-line) inset;
      color: var(--hv-text);
      cursor: pointer;
    }
  }

  .domain-picker {
    position: relative;
  }

  .domain-value {
    display: flex;
    align-items: center;
    gap: 2px;
    font-size: 14px;
    font-weight: 500;
    color: var(--hv-text);

    .setting-icon {
      top: 0;
      color: var(--hv-hint);
    }
  }

  .btn {
    height: 56px;
    width: 100%;
    margin-top: 6px;
    border: none;
    border-radius: 14px;
    background: linear-gradient(100deg, var(--hv-gold-light), var(--hv-gold));
    color: #ffffff;
    font-size: 16px;
    font-weight: 600;
    letter-spacing: 0.01em;
    transition: filter .15s ease, transform .1s ease;

    &:hover, &:focus-visible {
      filter: brightness(1.05);
      color: #ffffff;
    }

    &:active {
      transform: scale(0.99);
      filter: brightness(0.96);
    }

    .btn-arrow {
      margin-left: 10px;
    }
  }

  .divider {
    display: flex;
    align-items: center;
    gap: 14px;
    margin: 22px 0 16px;
    font-size: 12px;
    color: var(--hv-hint);

    &::before, &::after {
      content: "";
      flex: 1;
      height: 1px;
      background: var(--hv-line);
    }
  }

  .oauth-row {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(0, 1fr));
    gap: 12px;
  }

  .social-btn {
    height: 50px;
    margin: 0;
    border-radius: 12px;
    border: 1px solid var(--hv-line);
    background: var(--hv-field);
    color: var(--hv-text);
    font-size: 14px;
    font-weight: 500;
  }

  .switch {
    margin-top: 20px;
    text-align: center;
    font-size: 14px;
    color: var(--hv-muted);

    span {
      color: var(--hv-green);
      font-weight: 600;
      cursor: pointer;
    }
  }

  .secure-note {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 6px;
    margin-top: 20px;
    font-size: 12px;
    color: var(--hv-hint);
    text-align: center;
    @media (max-width: 767px) {
      font-size: 11px;
    }
  }
}

:deep(.el-select-dropdown__item) {
  padding: 0 10px;
}

:deep(.bind-dialog) {
  width: 400px !important;
  @media (max-width: 440px) {
    width: calc(100% - 40px) !important;
    margin-right: 20px !important;
    margin-left: 20px !important;
  }
}

.bind-container {
  display: grid;
  grid-template-columns: 1fr;
  gap: 15px;
}

.setting-icon {
  position: relative;
  top: 6px;
}

.github {
  position: fixed;
  width: 35px;
  height: 35px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  background: var(--el-bg-color);
  bottom: 10px;
  right: 10px;
  z-index: 1000;
  border: 1px solid var(--el-border-color-light);
  box-shadow: var(--el-box-shadow-light);
  cursor: pointer;
}

:deep(.el-input-group__append) {
  padding: 0 !important;
  padding-left: 8px !important;
  padding-right: 4px !important;
  background: var(--el-bg-color);
  border-radius: 0 8px 8px 0;
}

:deep(.el-button+.el-button) {
  margin: 0;
}

.auth-turnstile {
  margin-bottom: 18px;
}

.turnstile-error {
  font-size: 12px;
  color: var(--el-color-danger);
}

.select {
  position: absolute;
  right: 30px;
  width: 100px;
  opacity: 0;
  pointer-events: none;
  visibility: hidden;
}

.custom-style {
  margin-bottom: 10px;
}

.custom-style .el-segmented {
  --el-border-radius-base: 6px;
  width: 180px;
}


.oauth-loading {
  position: fixed;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--loadding-background);
  left: 0;
  z-index: 20;
  top: 0;
  width: 100%;
  height: 100%;
}

.loading-show {
  transition: all 200ms ease 200ms;
  opacity: 1;
}

.loading-hide {
  pointer-events: none;
  transition: var(--loading-hide-transition);
  opacity: 0;
}

#login-box {
  position: relative;
  background: linear-gradient(to bottom, #2980b9, #6dd5fa, #fff);
  font-family: 'Be Vietnam Pro', system-ui, -apple-system, 'Segoe UI', sans-serif;
  height: 100%;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  display: grid;
  grid-template-columns: 1fr;
}


#background-wrap {
  height: 100%;
  z-index: 0;
}

@keyframes animateCloud {
  0% {
    margin-left: -500px;
  }

  100% {
    margin-left: 100%;
  }
}

.x1 {
  animation: animateCloud 30s linear infinite;
  transform: scale(0.65);
}

.x2 {
  animation: animateCloud 15s linear infinite;
  transform: scale(0.3);
}

.x3 {
  animation: animateCloud 25s linear infinite;
  transform: scale(0.5);
}

.x4 {
  animation: animateCloud 13s linear infinite;
  transform: scale(0.4);
}

.x5 {
  animation: animateCloud 20s linear infinite;
  transform: scale(0.55);
}

.cloud {
  background: linear-gradient(to bottom, #fff 5%, #f1f1f1 100%);
  border-radius: 100px;
  box-shadow: 0 8px 5px rgba(0, 0, 0, 0.1);
  height: 120px;
  width: 350px;
  position: relative;
}

.cloud:after,
.cloud:before {
  content: "";
  position: absolute;
  background: #fff;
  z-index: -1;
}

.cloud:after {
  border-radius: 100px;
  height: 100px;
  left: 50px;
  top: -50px;
  width: 100px;
}

.cloud:before {
  border-radius: 200px;
  height: 180px;
  width: 180px;
  right: 50px;
  top: -90px;
}

</style>
