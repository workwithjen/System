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
        class="mb-4 text-center text-sm font-medium text-green-600"
    >
        A new verification link has been sent to the email address you provided
        during registration.
    </div>

    <Form
        v-bind="send.form()"
        class="space-y-6 text-center"
        v-slot="{ processing }"
    >
        <Button :disabled="processing" variant="secondary">
            <Spinner v-if="processing" />
            Resend verification email
        </Button>

        <TextLink :href="logout()" as="button" class="mx-auto block text-sm">
            Log out
        </TextLink>
    </Form>
</template>

<style>
.login-form {
    position: relative;
}

.field-enter {
    animation: field-enter 550ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

.field-enter-delay {
    animation-delay: 90ms;
}

.remember-enter {
    animation: field-enter 550ms 180ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

.login-button {
    animation: field-enter 550ms 270ms cubic-bezier(0.22, 1, 0.36, 1) both;
    position: relative;
}

.login-button::after {
    content: '';
    position: absolute;
    inset: 0;
    transform: translateX(-120%) skewX(-18deg);
    background: linear-gradient(90deg, transparent, rgb(255 255 255 / 30%), transparent);
    transition: transform 650ms ease;
}

.login-button:hover::after {
    transform: translateX(120%) skewX(-18deg);
}

.signup-enter {
    animation: field-enter 550ms 340ms cubic-bezier(0.22, 1, 0.36, 1) both;
}

.status-enter-active,
.status-leave-active {
    transition: all 220ms ease;
}

.status-enter-from,
.status-leave-to {
    opacity: 0;
    transform: translateY(-8px) scale(0.98);
}

@keyframes field-enter {
    from {
        opacity: 0;
        transform: translateY(12px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media (prefers-reduced-motion: reduce) {
    .field-enter,
    .remember-enter,
    .login-button,
    .signup-enter {
        animation: none;
    }

    .login-button,
    .login-input {
        transition-duration: 0.01ms;
    }
}
</style>