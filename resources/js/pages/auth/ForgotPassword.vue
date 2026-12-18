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
        class="mb-5 rounded-lg border border-[#0ea5e9]/30 bg-[#0ea5e9]/10 px-4 py-3 text-center text-sm font-medium text-[#0284c7]"
    >
        {{ status }}
    </div>

    <div class="space-y-6">
        <Form v-bind="email.form()" v-slot="{ errors, processing }">
            <div class="grid gap-2">
                <Label for="email" class="font-medium text-slate-700">
                    Email address
                </Label>
                <Input
                    id="email"
                    type="email"
                    name="email"
                    autocomplete="off"
                    v-focus
                    placeholder="email@example.com"
                    class="border-slate-300 transition-colors focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />
                <InputError :message="errors.email" />
            </div>

            <div class="my-6 flex items-center justify-start">
                <Button
                    class="w-full bg-[#0ea5e9] text-white shadow-sm transition-all hover:bg-[#0284c7] hover:shadow-md disabled:opacity-60"
                    :disabled="processing"
                    data-test="email-password-reset-link-button"
                >
                    <Spinner v-if="processing" />
                    Email password reset link
                </Button>
            </div>
        </Form>

        <div class="space-x-1 text-center text-sm text-slate-500">
            <span>Or, return to</span>
            <TextLink
                :href="login()"
                class="font-medium text-[#0ea5e9] transition-colors hover:text-[#0284c7]"
            >
                log in
            </TextLink>
        </div>
    </div>
</template>
