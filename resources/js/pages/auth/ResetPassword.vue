<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import { ref } from 'vue';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import { update } from '@/routes/password';

defineOptions({
    layout: {
        title: 'Reset password',
        description: 'Please enter your new password below',
    },
});

const props = defineProps<{
    token: string;
    email: string;
    passwordRules: string;
}>();

const inputEmail = ref(props.email);
</script>

<template>
    <Head title="Reset password" />

    <main class="reset-password-page">
        <section class="reset-password-card login-form" aria-labelledby="reset-password-title">
            <div class="reset-password-heading">
                <div class="reset-password-icon" aria-hidden="true">
                    <svg viewBox="0 0 24 24" fill="none">
                        <path d="M7 10V7a5 5 0 0 1 10 0v3" />
                        <rect x="5" y="10" width="14" height="11" rx="3" />
                        <path d="M12 14v3" />
                    </svg>
                </div>
                <h1 id="reset-password-title">Reset password</h1>
                <p>Choose a new password for your account.</p>
            </div>

            <Form
                v-bind="update.form()"
                :transform="(data) => ({ ...data, token: props.token, email: props.email })"
                :reset-on-success="['password', 'password_confirmation']"
                v-slot="{ errors, processing }"
            >
                <div class="form-fields">
                    <div class="form-field">
                        <label for="email">Email</label>
                        <input
                            id="email"
                            type="email"
                            name="email"
                            autocomplete="email"
                            v-model="inputEmail"
                            class="form-control"
                            readonly
                        />
                        <InputError :message="errors.email" />
                    </div>

                    <div class="form-field">
                        <label for="password">New password</label>
                        <PasswordInput
                            id="password"
                            name="password"
                            autocomplete="new-password"
                            class="form-control"
                            autofocus
                            placeholder="Enter new password"
                            :passwordrules="passwordRules"
                        />
                        <InputError :message="errors.password" />
                    </div>

                    <div class="form-field">
                        <label for="password_confirmation">Confirm password</label>
                        <PasswordInput
                            id="password_confirmation"
                            name="password_confirmation"
                            autocomplete="new-password"
                            class="form-control"
                            placeholder="Confirm new password"
                            :passwordrules="passwordRules"
                        />
                        <InputError :message="errors.password_confirmation" />
                    </div>

                    <button
                        type="submit"
                        class="submit-button"
                        :disabled="processing"
                        data-test="reset-password-button"
                    >
                        <span v-if="processing" class="submit-button-spinner" aria-hidden="true"></span>
                        Reset password
                    </button>
                </div>
            </Form>
        </section>
    </main>
</template>

<style scoped>
.reset-password-page {
    display: grid;
    place-items: center;
    min-height: 100%;
    padding: 24px 16px;
}

.reset-password-card {
    width: min(100%, 430px);
    animation: fadeIn 0.5s ease-in-out;
}

.reset-password-heading {
    margin-bottom: 28px;
    text-align: center;
}

.reset-password-heading h1 {
    margin: 14px 0 6px;
    font-size: 26px;
    line-height: 1.2;
    font-weight: 700;
}

.reset-password-heading p {
    margin: 0;
    color: hsl(var(--muted-foreground));
    font-size: 14px;
}

.reset-password-icon {
    display: grid;
    place-items: center;
    width: 56px;
    height: 56px;
    margin: 0 auto;
    border-radius: 16px;
    color: #0284c7;
    background: #e0f2fe;
    border: 1px solid rgba(14, 165, 233, 0.35);
}

.reset-password-icon svg {
    width: 26px;
    height: 26px;
    stroke: currentColor;
    stroke-width: 1.8;
    stroke-linecap: round;
    stroke-linejoin: round;
}

.form-fields {
    display: grid;
    gap: 1.25rem;
}

.form-field {
    display: grid;
    gap: 0.625rem;
}

.form-field :deep(label) {
    font-size: 0.875rem;
    font-weight: 600;
}

.form-control {
    height: 3rem;
    padding: 0 1rem;
    border-radius: 0.5rem;
    border: 1px solid hsl(var(--border) / 0.8);
    background: hsl(var(--background));
    transition: all 0.2s ease-in-out;
}

.form-control:focus {
    transform: translateY(-1px);
    border-color: #0ea5e9;
    outline: none;
    box-shadow: 0 0 0 4px #e0f2fe;
}

.form-control[readonly] {
    color: hsl(var(--foreground) / 0.65);
    background: hsl(var(--muted));
}

.submit-button {
    width: 100%;
    height: 3rem;
    margin-top: 6px;
    border: 0;
    border-radius: 0.5rem;
    background: #0ea5e9;
    color: #fff;
    font-size: 1rem;
    font-weight: 600;
    box-shadow: 0 10px 15px -3px rgba(14, 165, 233, 0.2);
    transition: all 0.3s ease-in-out;
}

.submit-button:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.submit-button:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.submit-button:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

.submit-button:disabled {
    cursor: not-allowed;
    opacity: 0.7;
}

.submit-button-spinner {
    width: 16px;
    height: 16px;
    border: 2px solid rgba(255, 255, 255, 0.45);
    border-top-color: #fff;
    border-radius: 50%;
    animation: submit-button-spin 700ms linear infinite;
}

:global(.dark) .reset-password-icon {
    color: #38bdf8;
    background: rgba(8, 47, 73, 0.6);
    border-color: rgba(56, 189, 248, 0.35);
}

:global(.dark) .form-control:focus {
    box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
}

@keyframes submit-button-spin {
    to {
        transform: rotate(360deg);
    }
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

@media (prefers-reduced-motion: reduce) {
    .reset-password-card,
    .form-control,
    .submit-button {
        animation: none;
        transition: none;
    }
}

@media (max-width: 480px) {
    .reset-password-page {
        align-items: start;
        padding-top: 18px;
    }

    .reset-password-heading {
        margin-bottom: 22px;
    }
}
</style>

