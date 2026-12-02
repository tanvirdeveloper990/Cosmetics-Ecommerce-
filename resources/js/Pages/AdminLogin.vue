<script setup>
import { Head, useForm } from '@inertiajs/vue3';
import { Eye, EyeOff, LockKeyhole, Mail, LoaderCircle } from '@lucide/vue';
import { ref } from 'vue';

defineProps({ branding: Object });
const form = useForm({ email: '', password: '', remember: false });
const visible = ref(false);
function submit() {
    form.post('/admin/login', { onSuccess: () => form.reset('password') });
}
</script>

<template>
    <Head title="Admin login" />
    <main class="admin-signin">
        <div class="signin-shell">
            <section class="signin-card" aria-labelledby="signin-title">
                <a href="/" class="signin-store-logo"><img v-if="branding?.header_logo" :src="branding.header_logo" :alt="branding.company_name" /><span v-else>{{ branding?.company_name || 'Storefront' }}</span></a>
                <h1 id="signin-title">Admin sign in</h1>
                <p class="signin-description">Sign in with your store team account.</p>
                <form @submit.prevent="submit" novalidate class="signin-form">
                    <div class="signin-field">
                        <label for="admin-email">Email address</label>
                        <div class="signin-input" :class="{ 'has-error': form.errors.email }"><Mail :size="18" /><input id="admin-email" v-model="form.email" type="email" autocomplete="username" placeholder="you@example.com" required :aria-invalid="!!form.errors.email" :aria-describedby="form.errors.email ? 'admin-email-error' : undefined" /></div>
                        <p v-if="form.errors.email" id="admin-email-error" role="alert" class="signin-error">{{ form.errors.email }}</p>
                    </div>
                    <div class="signin-field">
                        <label for="admin-password">Password</label>
                        <div class="signin-input" :class="{ 'has-error': form.errors.password }"><LockKeyhole :size="18" /><input id="admin-password" v-model="form.password" :type="visible ? 'text' : 'password'" autocomplete="current-password" placeholder="Enter your password" required :aria-invalid="!!form.errors.password" :aria-describedby="form.errors.password ? 'admin-password-error' : undefined" /><button class="signin-reveal" type="button" :aria-label="visible ? 'Hide password' : 'Show password'" :aria-pressed="visible" aria-controls="admin-password" @click="visible = !visible"><component :is="visible ? EyeOff : Eye" :size="18" /></button></div>
                        <p v-if="form.errors.password" id="admin-password-error" role="alert" class="signin-error">{{ form.errors.password }}</p>
                    </div>
                    <label class="signin-remember"><input v-model="form.remember" type="checkbox" /><span>Keep me signed in</span></label>
                    <button class="signin-submit" type="submit" :disabled="form.processing"><LoaderCircle v-if="form.processing" :size="18" class="signin-spinner" /><span>{{ form.processing ? 'Signing in…' : 'Sign in to workspace' }}</span></button>
                </form>
            </section>
        </div>
    </main>
</template>

<style scoped>
.admin-signin {
    display: grid;
    min-height: 100svh;
    place-items: center;
    padding: clamp(18px, 5vw, 64px);
    background: #f8eef2;
    color: #241c20;
}
.signin-shell {
    display: grid;
    width: min(100%, 480px);
    overflow: hidden;
    border: 1px solid #e8dbe1;
    border-radius: 22px;
    background: white;
    box-shadow: 0 24px 64px #42233417;
}
.signin-card { padding: clamp(25px, 5vw, 56px); }
.signin-store-logo { display: inline-flex; margin-bottom: 26px; color: #241c20; font-weight: 700; }
.signin-store-logo img { width: auto; max-width: 190px; max-height: 62px; object-fit: contain; }
.signin-card h1 { margin: 0; font-size: clamp(28px, 4vw, 39px); font-weight: 750; letter-spacing: -.035em; }
.signin-description { margin: 7px 0 26px; color: #665a60; font-size: 14px; }
.signin-form { display: grid; gap: 17px; }
.signin-field label { display: block; margin-bottom: 7px; font-size: 14px; font-weight: 650; }
.signin-input {
    display: flex;
    min-height: 48px;
    align-items: center;
    gap: 10px;
    padding: 0 12px;
    border: 1px solid #decfd6;
    border-radius: 9px;
    background: #fffcfd;
    color: #856573;
}
.signin-input:focus-within { border-color: #a95273; box-shadow: 0 0 0 3px #a9527322; }
.signin-input > svg { flex-shrink: 0; }
.signin-input input { width: 100%; min-width: 0; border: 0; background: transparent; color: #241c20; outline: none; box-shadow: none; }
.signin-input.has-error { border-color: #a63747; }
.signin-error { margin: 6px 0 0; color: #a63747; font-size: 13px; }
.signin-reveal { display: grid; flex-shrink: 0; min-width: 32px; min-height: 32px; place-items: center; border-radius: 6px; }
.signin-reveal:hover { background: #f7e8ee; }
.signin-remember { display: flex; align-items: center; gap: 8px; width: fit-content; color: #665a60; font-size: 14px; }
.signin-remember input { width: 16px; height: 16px; accent-color: #763248; }
.signin-submit {
    display: flex;
    min-height: 48px;
    align-items: center;
    justify-content: center;
    gap: 9px;
    border-radius: 9px;
    background: #242424;
    color: white;
    font-size: 14px;
    font-weight: 700;
}
.signin-submit:hover:enabled { background: #763248; }
.signin-submit:disabled { opacity: .65; }
.signin-spinner { animation: signin-spin 1s linear infinite; }
@keyframes signin-spin { to { transform: rotate(360deg); } }
@media (prefers-reduced-motion: reduce) { .signin-spinner { animation: none; } }
</style>
