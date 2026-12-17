<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { login } from '@/routes';
import { email } from '@/routes/password';

defineOptions({
    layout: {
        title: 'Forgot password',
        description: 'Enter your email to receive a password reset link',
    },
});

defineProps<{
    status?: string;
}>();
</script>

<template>
    <Head title="Forgot password" />

    <div
        v-if="status"
        class="forgot-password-status"
    >
        {{ status }}
    </div>

    <div class="login-form forgot-password-form">
        <Form v-bind="email.form()" v-slot="{ errors, processing }">
            <div class="forgot-password-field">
                <Label for="email">Email address</Label>
                <Input
                    id="email"
                    class="login-input"
                    type="email"
                    name="email"
                    autocomplete="off"
                    v-focus
                    placeholder="email@example.com"
                />
                <InputError :message="errors.email" />
            </div>

            <div class="forgot-password-actions">
                <Button
                    class="forgot-password-submit"
                    :disabled="processing"
                    data-test="email-password-reset-link-button"
                >
                    <Spinner v-if="processing" />
                    Email password reset link
                </Button>
            </div>
        </Form>

        <div class="forgot-password-login-link">
            <span>Or, return to</span>
            <TextLink class="text-link" :href="login()">log in</TextLink>
        </div>
    </div>
</template>

<style scoped>
.login-form {
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
    animation: fadeIn 0.5s ease-in-out;
}

.forgot-password-status {
    margin-bottom: 1.25rem;
    padding: 0.75rem 1rem;
    border: 1px solid rgba(167, 243, 208, 0.7);
    border-radius: 0.75rem;
    background: #ecfdf5;
    color: #047857;
    text-align: center;
    font-size: 0.875rem;
    font-weight: 500;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.forgot-password-form {
    gap: 10px;
}

.forgot-password-field {
    display: grid;
    gap: 0.625rem;
}

.field-enter-delay {
    animation-delay: 0.1s;
}

.login-input {
    height: 3rem;
    padding: 0 1rem;
    border-radius: 0.5rem;
    border: 1px solid hsl(var(--border) / 0.8);
    background: hsl(var(--background));
    transition: all 0.2s ease-in-out;
}

.login-input:focus {
    transform: translateY(-1px);
    border-color: #0ea5e9;
    outline: none;
    box-shadow: 0 0 0 4px #e0f2fe;
}

.text-link {
    color: #0284c7;
    font-size: 0.875rem;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.2s ease-in-out;
}

.text-link:hover {
    color: #075985;
}

.forgot-password-actions {
    display: flex;
    align-items: center;
    justify-content: flex-start;
}

.forgot-password-submit {
    width: 100%;
    height: 3rem;
    border: 0;
    border-radius: 0.5rem;
    background: #0ea5e9;
    color: #fff;
    font-size: 1rem;
    font-weight: 600;
    box-shadow: 0 10px 15px -3px rgba(14, 165, 233, 0.2);
    transition: all 0.3s ease-in-out;
    cursor: pointer;
}

.forgot-password-submit:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.forgot-password-submit:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.forgot-password-submit:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

.forgot-password-submit:disabled {
    cursor: not-allowed;
    opacity: 0.7;
}

.forgot-password-login-link {
    text-align: center;
    font-size: 0.875rem;
    color: hsl(var(--muted-foreground));
}

.forgot-password-login-link > * + * {
    margin-left: 0.25rem;
}

:global(.dark) .forgot-password-status {
    border-color: rgba(6, 95, 70, 0.6);
    background: rgba(2, 44, 34, 0.4);
    color: #6ee7b7;
}

:global(.dark) .text-link {
    color: #38bdf8;
}

:global(.dark) .text-link:hover {
    color: #7dd3fc;
}

:global(.dark) .login-input:focus {
    box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
}

@media (prefers-reduced-motion: reduce) {
    .login-form,
    .login-input,
    .forgot-password-submit,
    .text-link {
        animation: none;
        transition: none;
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
</style>

