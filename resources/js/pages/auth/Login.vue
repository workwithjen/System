
<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Checkbox } from '@/components/ui/checkbox';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { register } from '@/routes';
import { store } from '@/routes/login';
import { request } from '@/routes/password';

defineOptions({
    layout: {
        title: 'Welcome back',
        description: 'Enter your email and password to continue.',
    },
});

defineProps<{
    status?: string;
    canResetPassword: boolean;
}>();
</script>

<template>
    <Head title="Login" />

    <Transition name="status">
        <div v-if="status" class="status-message">
            {{ status }}
        </div>
    </Transition>

    <Form
        v-bind="store.form()"
        :reset-on-success="['password']"
        v-slot="{ errors, processing }"
        class="login-form"
    >
        <div class="form-fields">
            <div class="field-enter">
                <Label for="email" class="field-label">Email address</Label>

                <Input
                    id="email"
                    type="email"
                    name="email"
                    required
                    v-focus
                    autocomplete="email"
                    placeholder="Enter your email"
                    class="login-input"
                />

                <InputError :message="errors.email" />
            </div>

            <div class="field-enter field-enter-delay">
                <div class="password-heading">
                    <Label for="password" class="field-label">Password</Label>

                    <TextLink
                        v-if="canResetPassword"
                        :href="request()"
                        class="forgot-link"
                    >
                        Forgot password?
                    </TextLink>
                </div>

                <PasswordInput
                    id="password"
                    name="password"
                    required
                    autocomplete="current-password"
                    placeholder="Enter your password"
                    class="login-input"
                />

                <InputError :message="errors.password" />
            </div>

            <div class="remember-enter">
                <Label for="remember" class="remember-label">
                    <Checkbox id="remember" name="remember" class="remember-checkbox" />
                    <span>Remember me</span>
                </Label>
            </div>

            <Button
                type="submit"
                class="login-button"
                :disabled="processing"
                data-test="login-button"
            >
                <Spinner v-if="processing" />
                {{ processing ? 'Logging in...' : 'Log in' }}
            </Button>
        </div>

        <div class="signup-enter">
            Don't have an account?
            <TextLink :href="register()" class="signup-link">
                Sign up
            </TextLink>
        </div>
    </Form>
</template>

<style>
.login-form {
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
    animation: fadeIn 0.5s ease-in-out;
}

.status-message {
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

.status-enter-active,
.status-leave-active {
    transition: opacity 0.2s ease;
}

.status-enter-from,
.status-leave-to {
    opacity: 0;
}

.form-fields {
    display: grid;
    gap: 1.25rem;
}

.field-enter {
    display: grid;
    gap: 0.625rem;
}

.field-enter-delay {
    animation-delay: 0.1s;
}

.field-label {
    font-size: 0.875rem;
    font-weight: 600;
}

.password-heading,
.remember-enter {
    display: flex;
    align-items: center;
    justify-content: space-between;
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

.forgot-link,
.signup-link {
    color: #0284c7;
    font-size: 0.875rem;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.2s ease-in-out;
}

.forgot-link:hover,
.signup-link:hover {
    color: #075985;
}

.remember-label {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    color: hsl(var(--foreground) / 0.8);
    font-size: 0.875rem;
    cursor: pointer;
    transition: color 0.2s ease-in-out;
}

.remember-label:hover {
    color: #0284c7;
}

.remember-checkbox {
    width: 1rem;
    height: 1rem;
    transition: transform 0.2s ease-in-out;
}

.remember-checkbox:hover {
    transform: scale(1.1);
}

.login-button {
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

.login-button:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.login-button:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.login-button:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

.login-button:disabled {
    cursor: not-allowed;
    opacity: 0.7;
}

.signup-enter {
    text-align: center;
    font-size: 0.875rem;
    color: hsl(var(--muted-foreground));
}

.signup-link {
    margin-left: 0.25rem;
}

:global(.dark) .status-message {
    border-color: rgba(6, 95, 70, 0.6);
    background: rgba(2, 44, 34, 0.4);
    color: #6ee7b7;
}

:global(.dark) .forgot-link,
:global(.dark) .signup-link {
    color: #38bdf8;
}

:global(.dark) .forgot-link:hover,
:global(.dark) .signup-link:hover {
    color: #7dd3fc;
}

:global(.dark) .login-input:focus {
    box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
}

@media (prefers-reduced-motion: reduce) {
    .login-form,
    .login-input,
    .login-button,
    .forgot-link,
    .signup-link,
    .remember-label,
    .remember-checkbox {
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
