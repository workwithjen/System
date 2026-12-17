<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import { Button } from '@/components/ui/button';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { store } from '@/routes/password/confirm';
import {
    index as confirmOptions,
    store as confirmStore,
} from '@/actions/Laravel/Passkeys/Http/Controllers/PasskeyConfirmationController';
import PasskeyVerify from '@/components/PasskeyVerify.vue';

defineOptions({
    layout: {
        title: 'Confirm password',
        description:
            'This is a secure area of the application. Please confirm your password before continuing.',
    },
});
</script>

<template>
    <Head title="Confirm password" />

    <PasskeyVerify
        :routes="{
            options: confirmOptions(),
            submit: confirmStore(),
        }"
        label="Confirm with passkey"
        loading-label="Confirming..."
        separator="Or confirm with password"
    />

    <Form
        v-bind="store.form()"
        reset-on-success
        v-slot="{ errors, processing }"
        class="login-form confirm-password-form"
    >
        <div class="form-stack">
            <div class="password-field-grid">
                <Label htmlFor="password">Password</Label>
                <PasswordInput
                    id="password"
                    name="password"
                    class="password-field"
                    required
                    autocomplete="current-password"
                    autofocus
                />

                <InputError :message="errors.password" />
            </div>

            <div class="confirm-password-actions">
                <Button
                    class="confirm-password-button"
                    :disabled="processing"
                    data-test="confirm-password-button"
                >
                    <Spinner v-if="processing" />
                    Confirm password
                </Button>
            </div>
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

.form-stack {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.password-field-grid {
    display: grid;
    gap: 0.625rem;
}

.password-field {
    display: block;
    width: 100%;
    height: 3rem;
    margin-top: 0.25rem;
    padding: 0 1rem;
    border-radius: 0.5rem;
    transition: all 0.2s ease-in-out;
}

.password-field:focus {
    transform: translateY(-1px);
    border-color: #0ea5e9;
    outline: none;
    box-shadow: 0 0 0 4px #e0f2fe;
}

.confirm-password-actions {
    display: flex;
    align-items: center;
}

.confirm-password-button {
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
}

.confirm-password-button:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.confirm-password-button:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.confirm-password-button:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

:global(.dark) .password-field:focus {
    box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
}

@media (prefers-reduced-motion: reduce) {
    .login-form,
    .password-field,
    .confirm-password-button {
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
