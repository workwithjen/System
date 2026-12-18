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

    <div
        v-if="status"
        class="mb-5 rounded-xl border border-[#0ea5e9]/20 bg-[#0ea5e9]/10 px-4 py-3 text-center text-sm font-medium text-[#0ea5e9]"
    >
        {{ status }}
    </div>

    <Form
        v-bind="store.form()"
        :reset-on-success="['password']"
        v-slot="{ errors, processing }"
        class="flex flex-col gap-6"
    >
        <div class="grid gap-5">
            <div class="grid gap-2">
                <Label
                    for="email"
                    class="text-sm font-semibold text-foreground"
                >
                    Email address
                </Label>

                <Input
                    id="email"
                    type="email"
                    name="email"
                    required
                    v-focus
                    autocomplete="email"
                    placeholder="Enter your email"
                    class="h-11 rounded-xl border-border/80 bg-background px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />

                <InputError :message="errors.email" />
            </div>

            <div class="grid gap-2">
                <div class="flex items-center justify-between">
                    <Label
                        for="password"
                        class="text-sm font-semibold text-foreground"
                    >
                        Password
                    </Label>

                    <TextLink
                        v-if="canResetPassword"
                        :href="request()"
                        class="text-sm font-medium text-[#0ea5e9] transition hover:text-[#0284c7]"
                    >
                        Forgot your password?
                    </TextLink>
                </div>

                <PasswordInput
                    id="password"
                    name="password"
                    required
                    autocomplete="current-password"
                    placeholder="Enter your password"
                    class="h-11 rounded-xl border-border/80 bg-background px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />

                <InputError :message="errors.password" />
            </div>

            <div class="flex items-center justify-between">
                <Label
                    for="remember"
                    class="flex cursor-pointer items-center gap-3 text-sm text-muted-foreground"
                >
                    <Checkbox
                        id="remember"
                        name="remember"
                        class="border-border data-[state=checked]:border-[#0ea5e9] data-[state=checked]:bg-[#0ea5e9]"
                    />
                    <span>Remember me</span>
                </Label>
            </div>

            <Button
                type="submit"
                class="mt-2 h-11 w-full rounded-xl bg-[#0ea5e9] text-base font-semibold text-white shadow-md shadow-[#0ea5e9]/20 transition hover:bg-[#0284c7] hover:shadow-lg hover:shadow-[#0ea5e9]/25 disabled:cursor-not-allowed disabled:opacity-60"
                :disabled="processing"
                data-test="login-button"
            >
                <Spinner v-if="processing" />

                {{ processing ? 'Logging in...' : 'Log in' }}
            </Button>
        </div>

        <div
            class="border-t border-border/70 pt-5 text-center text-sm text-muted-foreground"
        >
            Don't have an account?

            <TextLink
                :href="register()"
                class="ml-1 font-semibold text-[#0ea5e9] transition hover:text-[#0284c7]"
            >
                Sign up
            </TextLink>
        </div>
    </Form>
</template>
