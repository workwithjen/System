<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import TextLink from '@/components/TextLink.vue';
import { Button } from '@/components/ui/button';
import { Spinner } from '@/components/ui/spinner';
import { logout } from '@/routes';
import { send } from '@/routes/verification';

defineOptions({
    layout: {
        title: 'Email verification',
        description:
            'Please verify your email address by clicking on the link we just emailed to you.',
    },
});

defineProps<{
    status?: string;
}>();
</script>

<template>
    <Head title="Email verification" />

    <div
        v-if="status === 'verification-link-sent'"
        class="status-message"
    >
        A new verification link has been sent to the email address you provided
        during registration.
    </div>

    <Form
        v-bind="send.form()"
        class="verification-actions login-form"
        v-slot="{ processing }"
    >
        <Button
            :disabled="processing"
            variant="secondary"
            class="verification-button login-button"
        >
            <Spinner v-if="processing" />
            Resend verification email
        </Button>

        <TextLink :href="logout()" as="button" class="signup-link verification-logout">
            Log out
        </TextLink>
    </Form>
</template>

<style>
.login-form {
    display: flex;
    flex-direction: column;
    gap: 1.75rem;
    animation: fadeIn 0.5s ease-in-out;
}

.verification-actions {
    width: 100%;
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

.verification-button {
    position: relative;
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

.signup-link {
    color: #0284c7;
    font-size: 0.875rem;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.2s ease-in-out;
}

.signup-link:hover {
    color: #075985;
}

.verification-logout {
    align-self: center;
}

:global(.dark) .status-message {
    border-color: rgba(6, 95, 70, 0.6);
    background: rgba(2, 44, 34, 0.4);
    color: #6ee7b7;
}

:global(.dark) .signup-link {
    color: #38bdf8;
}

:global(.dark) .signup-link:hover {
    color: #7dd3fc;
}

@media (prefers-reduced-motion: reduce) {
    .login-form,
    .login-button,
    .signup-link {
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

