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

    <div class="mx-auto w-full max-w-md space-y-6 text-center">
        <div
            v-if="status === 'verification-link-sent'"
            class="rounded-xl border border-sky-200 bg-sky-50 px-4 py-3 text-sm font-medium text-sky-700 shadow-sm"
        >
            A new verification link has been sent to the email address you
            provided during registration.
        </div>

        <div
            class="rounded-2xl border border-sky-100 bg-white/80 px-6 py-8 shadow-lg shadow-sky-100/50"
        >
            <div
                class="mx-auto mb-5 flex size-12 items-center justify-center rounded-full bg-sky-100 text-sky-500"
                aria-hidden="true"
            >
                <svg
                    class="size-6"
                    xmlns="http://www.w3.org/2000/svg"
                    viewBox="0 0 24 24"
                    fill="none"
                    stroke="currentColor"
                    stroke-width="1.8"
                    stroke-linecap="round"
                    stroke-linejoin="round"
                >
                    <rect width="18" height="14" x="3" y="5" rx="2" />
                    <path d="m3 7 9 6 9-6" />
                </svg>
            </div>

            <h1 class="text-xl font-semibold tracking-tight text-slate-900">
                Check your email
            </h1>

            <p class="mt-2 text-sm leading-6 text-slate-500">
                Click the verification link in the email we sent you to
                continue.
            </p>

            <Form
                v-bind="send.form()"
                class="mt-6 space-y-4"
                v-slot="{ processing }"
            >
                <Button
                    :disabled="processing"
                    class="w-full border-[#0ea5e9] bg-[#0ea5e9] text-white shadow-sm shadow-sky-200 hover:border-sky-600 hover:bg-sky-600"
                >
                    <Spinner v-if="processing" />
                    Resend verification email
                </Button>

                <TextLink
                    :href="logout()"
                    as="button"
                    class="mx-auto block text-sm font-medium text-sky-600 transition-colors hover:text-sky-700"
                >
                    Log out
                </TextLink>
            </Form>
        </div>
    </div>
</template>
