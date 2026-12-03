<template>
  <main class="login-screen">
    <div class="login-frame">
      <section class="brand-panel" aria-label="Qmexai ERP">
        <div class="brand-lockup">
          <div class="brand-mark">Q</div>
          <div><span class="brand-name">QMEXAI</span><span class="brand-tag">ERP</span></div>
        </div>
        <div class="brand-rule"></div>
        <p class="brand-caption">Enterprise operations</p>
        <div class="brand-index"><span>WORKSPACE</span><span>01 / 01</span></div>
      </section>

      <section class="form-panel">
        <div class="form-heading">
          <p class="form-kicker">Secure access</p>
          <h1>Welcome back</h1>
          <p>Sign in to your company workspace.</p>
        </div>

        <form @submit.prevent="handleLogin" class="login-form">
          <label>
            Work email
            <input v-model.trim="email" type="email" required autocomplete="username" placeholder="name@qmexai.com" />
          </label>

          <label>
            Password
            <input v-model="password" type="password" required autocomplete="current-password" placeholder="Enter your password" />
          </label>

          <p v-if="error" class="login-error" role="alert">{{ error }}</p>

          <button type="submit" :disabled="loading" class="login-submit">
            <span>{{ loading ? 'Authenticating...' : 'Sign in' }}</span>
            <span aria-hidden="true">→</span>
          </button>
        </form>

        <div class="form-foot"><span>QMEXAI ERP</span><span>Secure employee sign-in</span></div>
      </section>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue';
import { useAuthStore } from '../stores/auth';
import { useRouter } from 'vue-router';

const email = ref('');
const password = ref('');
const error = ref('');
const loading = ref(false);
const authStore = useAuthStore();
const router = useRouter();

const handleLogin = async () => {
  loading.value = true;
  error.value = '';
  try {
    await authStore.login(email.value, password.value);
    router.push('/dashboard');
  } catch (err) {
    console.error("Login failed:", err); // Detailed error logging
    error.value = "Invalid credentials or account blocked. Check console for details.";
    if (err.response && err.response.data) {
      console.error("Backend error details:", err.response.data);
      const backendError = err.response.data.detail || err.response.data.error;
      if (backendError) {
        error.value = backendError;
      }
    }
  } finally {
    loading.value = false;
  }
};
</script>

<style scoped>
.login-screen { min-height:100vh; display:grid; place-items:center; padding:24px; color:#f3f5f7; background-color:#101a26; background-image:linear-gradient(rgba(196,210,220,.035) 1px,transparent 1px),linear-gradient(90deg,rgba(196,210,220,.035) 1px,transparent 1px),radial-gradient(ellipse at 18% 0%,rgba(245,181,68,.12),transparent 42%); background-size:34px 34px,34px 34px,auto; }
.login-frame { width:min(920px,100%); min-height:540px; display:grid; grid-template-columns:.9fr 1.1fr; overflow:hidden; border:1px solid rgba(220,230,238,.13); border-radius:18px; background:#142130; box-shadow:0 30px 90px rgba(0,0,0,.38); animation:enter .45s ease-out both; }
.brand-panel { position:relative; display:flex; flex-direction:column; justify-content:space-between; padding:34px; background:linear-gradient(150deg,#1d3440 0%,#162b36 55%,#263526 100%); }
.brand-panel::after { content:""; position:absolute; inset:auto 0 0; height:36%; background:linear-gradient(0deg,rgba(245,181,68,.1),transparent); pointer-events:none; }
.brand-lockup { display:flex; align-items:center; gap:12px; position:relative; z-index:1; }
.brand-mark { width:42px; height:42px; display:grid; place-items:center; border-radius:12px; background:#f5b544; color:#19242b; font-size:22px; font-weight:900; }
.brand-name { display:block; font-size:14px; font-weight:800; letter-spacing:.12em; }
.brand-tag { display:block; margin-top:3px; color:#aab8bf; font-size:9px; font-weight:700; letter-spacing:.2em; }
.brand-rule { width:42px; height:3px; background:#f5b544; }
.brand-caption { margin-top:-100px; color:#e7edf0; font-size:24px; font-weight:600; }
.brand-index { display:flex; justify-content:space-between; color:#aab8bf; font-family:'JetBrains Mono',monospace; font-size:9px; letter-spacing:.12em; }
.form-panel { display:flex; flex-direction:column; justify-content:center; padding:clamp(28px,6vw,68px); background:#142130; }
.form-heading { margin-bottom:32px; }
.form-kicker { color:#f5b544; font-size:10px; font-weight:800; letter-spacing:.16em; text-transform:uppercase; }
.form-heading h1 { margin-top:9px; color:#f5f7f8; font-size:32px; line-height:1.15; font-weight:700; }
.form-heading > p:last-child { margin-top:9px; color:#98a8b3; font-size:13px; }
.login-form { display:grid; gap:20px; }
.login-form label { display:grid; gap:8px; color:#b6c1c8; font-size:11px; font-weight:700; }
.login-form input { width:100%; min-height:48px; border:1px solid rgba(220,230,238,.15); border-radius:9px; padding:0 14px; color:#f3f5f7; background:#0f1a25; font-size:13px; }
.login-form input:focus { border-color:#f5b544; outline:3px solid rgba(245,181,68,.15); }
.login-form input::placeholder { color:#657681; }
.login-submit { min-height:48px; display:flex; align-items:center; justify-content:space-between; padding:0 16px; border:0; border-radius:9px; color:#17232b; background:#f5b544; font-size:13px; font-weight:800; cursor:pointer; transition:background .18s,transform .18s; }
.login-submit:hover:not(:disabled) { background:#ffc75c; transform:translateY(-1px); }
.login-submit:disabled { opacity:.65; cursor:wait; }
.login-submit span:last-child { font-size:19px; }
.login-error { padding:10px 12px; border:1px solid rgba(251,113,133,.25); border-radius:8px; color:#fda4af; background:rgba(244,63,94,.1); font-size:12px; }
.form-foot { display:flex; justify-content:space-between; gap:12px; margin-top:34px; padding-top:16px; border-top:1px solid rgba(220,230,238,.1); color:#71828d; font-size:9px; letter-spacing:.08em; text-transform:uppercase; }
@keyframes enter { from { opacity:0; transform:translateY(8px); } to { opacity:1; transform:translateY(0); } }
@media (max-width:640px) { .login-screen { min-height:100svh; padding:14px; } .login-frame { min-height:0; grid-template-columns:1fr; border-radius:14px; } .brand-panel { min-height:116px; padding:20px; } .brand-rule,.brand-caption,.brand-index { display:none; } .form-panel { padding:28px 22px 22px; } .form-heading { margin-bottom:25px; } .form-heading h1 { font-size:27px; } .form-foot { margin-top:26px; } }
@media (prefers-reduced-motion:reduce) { .login-frame { animation:none; } .login-submit { transition:none; } }
</style>