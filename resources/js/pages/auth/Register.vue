<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { login } from '@/routes';
import { store } from '@/routes/register';

defineProps<{
    passwordRules: string;
}>();

defineOptions({
    layout: {
        title: 'Create an account',
        description: 'Enter your details below to create your account',
    },
});
</script>

<template>
    <Head title="Register" />

    <Form
        v-bind="store.form()"
        :reset-on-success="['password', 'password_confirmation']"
        v-slot="{ errors, processing }"
        class="login-form"
    >
        <div class="form-grid">
            <div class="field-grid">
                <Label for="name">Name</Label>
                <Input
                    id="name"
                    type="text"
                    required
                    v-focus
                    :tabindex="1"
                    autocomplete="name"
                    name="name"
                    placeholder="Full name"
                />
                <InputError :message="errors.name" />
            </div>

            <div class="field-grid">
                <Label for="email">Email address</Label>
                <Input
                    id="email"
                    type="email"
                    required
                    :tabindex="2"
                    autocomplete="email"
                    name="email"
                    placeholder="email@example.com"
                />
                <InputError :message="errors.email" />
            </div>

            <div class="field-grid">
                <Label for="password">Password</Label>
                <PasswordInput
                    id="password"
                    required
                    :tabindex="3"
                    autocomplete="new-password"
                    name="password"
                    placeholder="Password"
                    :passwordrules="passwordRules"
                    class="login-input"
                />
                <InputError :message="errors.password" />
            </div>

            <div class="field-grid">
                <Label for="password_confirmation">Confirm password</Label>
                <PasswordInput
                    id="password_confirmation"
                    required
                    :tabindex="4"
                    autocomplete="new-password"
                    name="password_confirmation"
                    placeholder="Confirm password"
                    class="login-input"
                    :passwordrules="passwordRules"
                />
                <InputError :message="errors.password_confirmation" />
            </div>

            <Button
                type="submit"
                class="register-button"
                tabindex="5"
                :disabled="processing"
                data-test="register-user-button"
            >
                <Spinner v-if="processing" />
                Create account
            </Button>
        </div>

        <div class="login-link-text">
            Already have an account?
            <TextLink
                :href="login()"
                class="text-link"
                :tabindex="6"
            >
                Log in
            </TextLink>
        </div>
    </Form>
</template>

<style scoped>
.login-form {
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
    animation: fadeIn 0.5s ease-in-out;
}

.form-grid {
    display: grid;
    gap: 1.25rem;
}

.field-grid {
    display: grid;
    gap: 0.625rem;
}

.field-grid :global(label) {
    font-size: 0.875rem;
    font-weight: 600;
}

.field-grid :deep(input) {
    height: 3rem;
    padding: 0 1rem;
    border-radius: 0.5rem;
    border: 1px solid hsl(var(--border) / 0.8);
    background: hsl(var(--background));
    transition: all 0.2s ease-in-out;
}

.field-grid :deep(input:focus) {
    transform: translateY(-1px);
    border-color: #0ea5e9;
    outline: none;
    box-shadow: 0 0 0 4px #e0f2fe;
}

.login-input {
    transition: all 0.2s ease-in-out;
}

.login-input:focus-within {
    transform: translateY(-1px);
}

.register-button {
    width: 100%;
    height: 3rem;
    margin-top: 0.5rem;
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

.register-button:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.register-button:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.register-button:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

.register-button:disabled {
    cursor: not-allowed;
    opacity: 0.7;
}

.login-link-text {
    text-align: center;
    font-size: 0.875rem;
    color: hsl(var(--muted-foreground));
}

.text-link {
    margin-left: 0.25rem;
    color: #0284c7;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.2s ease-in-out;
}

.text-link:hover {
    color: #075985;
}

:global(.dark) .text-link {
    color: #38bdf8;
}

:global(.dark) .text-link:hover {
    color: #7dd3fc;
}

:global(.dark) .field-grid :deep(input:focus) {
    box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
}

@media (prefers-reduced-motion: reduce) {
    .login-form,
    .login-input,
    .register-button,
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

