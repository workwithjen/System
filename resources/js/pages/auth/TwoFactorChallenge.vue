<script setup lang="ts">
import { Form, Head, setLayoutProps } from '@inertiajs/vue3';
import { computed, ref, watchEffect } from 'vue';
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import {
    InputOTP,
    InputOTPGroup,
    InputOTPSlot,
} from '@/components/ui/input-otp';
import { store } from '@/routes/two-factor/login';
import type { TwoFactorConfigContent } from '@/types';

const showRecoveryInput = ref<boolean>(false);
const code = ref<string>('');

const authConfigContent = computed<TwoFactorConfigContent>(() => {
    if (showRecoveryInput.value) {
        return {
            title: 'Recovery code',
            description:
                'Please confirm access to your account by entering one of your emergency recovery codes.',
            buttonText: 'login using an authentication code',
        };
    }

    return {
        title: 'Authentication code',
        description:
            'Enter the authentication code provided by your authenticator application.',
        buttonText: 'login using a recovery code',
    };
});

watchEffect(() => {
    setLayoutProps({
        title: authConfigContent.value.title,
        description: authConfigContent.value.description,
    });
});

const toggleRecoveryMode = (clearErrors: () => void): void => {
    showRecoveryInput.value = !showRecoveryInput.value;
    clearErrors();
    code.value = '';
};
</script>

<template>
    <Head title="Two-factor authentication" />

    <div class="login-form two-factor-form">
        <template v-if="!showRecoveryInput">
            <Form
                v-bind="store.form()"
                class="two-factor-form-fields"
                reset-on-error
                @error="code = ''"
                #default="{ errors, processing, clearErrors }"
            >
                <input type="hidden" name="code" :value="code" />
                <div class="otp-field">
                    <div class="otp-input-wrapper">
                        <InputOTP
                            id="otp"
                            v-model="code"
                            :maxlength="6"
                            :disabled="processing"
                            autofocus
                        >
                            <InputOTPGroup>
                                <InputOTPSlot
                                    v-for="index in 6"
                                    :key="index"
                                    :index="index - 1"
                                />
                            </InputOTPGroup>
                        </InputOTP>
                    </div>
                    <InputError :message="errors.code" />
                </div>
                <Button type="submit" class="continue-button" :disabled="processing"
                    >Continue</Button
                >
                <div class="mode-toggle">
                    <span>or you can </span>
                    <button
                        type="button"
                        class="mode-toggle-button"
                        @click="() => toggleRecoveryMode(clearErrors)"
                    >
                        {{ authConfigContent.buttonText }}
                    </button>
                </div>
            </Form>
        </template>

        <template v-else>
            <Form
                v-bind="store.form()"
                class="two-factor-form-fields"
                reset-on-error
                #default="{ errors, processing, clearErrors }"
            >
                <Input
                    name="recovery_code"
                    type="text"
                    class="login-input"
                    placeholder="Enter recovery code"
                    v-focus
                    required
                />
                <InputError :message="errors.recovery_code" />
                <Button type="submit" class="continue-button" :disabled="processing"
                    >Continue</Button
                >

                <div class="mode-toggle">
                    <span>or you can </span>
                    <button
                        type="button"
                        class="mode-toggle-button"
                        @click="() => toggleRecoveryMode(clearErrors)"
                    >
                        {{ authConfigContent.buttonText }}
                    </button>
                </div>
            </Form>
        </template>
    </div>
</template>

<style scoped>
.two-factor-form {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.two-factor-form-fields {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
}

.otp-field {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    text-align: center;
}

.otp-input-wrapper {
    display: flex;
    width: 100%;
    align-items: center;
    justify-content: center;
}

.continue-button {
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

.continue-button:hover:not(:disabled) {
    transform: translateY(-1px);
    background: #0284c7;
    box-shadow: 0 20px 25px -5px rgba(14, 165, 233, 0.3);
}

.continue-button:focus-visible {
    outline: 3px solid #0ea5e9;
    outline-offset: 2px;
}

.continue-button:active:not(:disabled) {
    transform: translateY(0) scale(0.98);
}

.continue-button:disabled {
    cursor: not-allowed;
    opacity: 0.7;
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

.mode-toggle {
    text-align: center;
    font-size: 0.875rem;
    line-height: 1.25rem;
    color: var(--muted-foreground);
}

.mode-toggle-button {
    color: var(--foreground);
    background: none;
    border: 0;
    padding: 0;
    text-decoration: underline;
    text-decoration-color: #d4d4d4;
    text-underline-offset: 4px;
    transition: color 300ms ease-out, text-decoration-color 300ms ease-out;
    cursor: pointer;
}

.mode-toggle-button:hover,
.mode-toggle-button:focus-visible {
    text-decoration-color: currentColor;
}

@media (prefers-color-scheme: dark) {
    .mode-toggle-button {
        text-decoration-color: #737373;
    }

    .login-input:focus {
        box-shadow: 0 0 0 4px rgba(8, 47, 73, 0.6);
    }
}

@media (prefers-reduced-motion: reduce) {
    .continue-button,
    .login-input,
    .mode-toggle-button {
        transition: none;
    }
}
</style>
