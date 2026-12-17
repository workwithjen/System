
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
        <div
            v-if="status"
            class="mb-5 rounded-xl border border-emerald-200/70 bg-emerald-50 px-4 py-3 text-center text-sm font-medium text-emerald-700 shadow-sm dark:border-emerald-800/60 dark:bg-emerald-950/40 dark:text-emerald-300"
        >
            {{ status }}
        </div>
    </Transition>

    <Form
        v-bind="store.form()"
        :reset-on-success="['password']"
        v-slot="{ errors, processing }"
        class="login-form flex flex-col gap-7"
    >
        <div class="grid gap-5">
            <div class="field-enter grid gap-2.5">
                <Label for="email" class="text-sm font-semibold">Email address</Label>

                <Input
                    id="email"
                    type="email"
                    name="email"
                    required
                    v-focus
                    autocomplete="email"
                    placeholder="Enter your email"
                    class="login-input h-12 rounded-lg border-border/80 bg-background px-4 transition-all duration-200 focus:-translate-y-px focus:border-sky-500 focus:ring-4 focus:ring-sky-100 dark:focus:ring-sky-950/60"
                />

                <InputError :message="errors.email" />
            </div>

            <div class="field-enter field-enter-delay grid gap-2.5">
                <div class="flex items-center justify-between">
                    <Label for="password" class="text-sm font-semibold">Password</Label>

                    <TextLink
                        v-if="canResetPassword"
                        :href="request()"
                        class="text-sm font-medium text-sky-600 transition-colors duration-200 hover:text-sky-800 dark:text-sky-400 dark:hover:text-sky-300"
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
                    class="login-input h-12 rounded-lg border-border/80 bg-background px-4 transition-all duration-200 focus:-translate-y-px focus:border-sky-500 focus:ring-4 focus:ring-sky-100 dark:focus:ring-sky-950/60"
                />

                <InputError :message="errors.password" />
            </div>

            <div class="remember-enter flex items-center justify-between">
                <Label
                    for="remember"
                    class="flex cursor-pointer items-center space-x-3 text-sm text-foreground/80 transition-colors duration-200 hover:text-sky-600"
                >
                    <Checkbox
                        id="remember"
                        name="remember"
                        class="size-4 transition-transform duration-200 hover:scale-110"
                    />
                    <span>Remember me</span>
                </Label>
            </div>

            <Button
                type="submit"
                class="login-button h-12 w-full rounded-lg bg-sky-500 text-base font-semibold text-white shadow-lg shadow-sky-500/20 transition-all duration-300 hover:-translate-y-px hover:bg-sky-600 hover:shadow-xl hover:shadow-sky-500/30 focus-visible:ring-sky-500 active:translate-y-0 active:scale-[0.98]"
                :disabled="processing"
                data-test="login-button"
            >
                <Spinner v-if="processing" />
                {{ processing ? 'Logging in...' : 'Log in' }}
            </Button>
        </div>

        <div class="signup-enter text-center text-sm text-muted-foreground">
            Don't have an account?
            <TextLink
                :href="register()"
                class="ml-1 font-semibold text-sky-600 transition-colors duration-200 hover:text-sky-800 dark:text-sky-400 dark:hover:text-sky-300"
            >
                Sign up
            </TextLink>
        </div>
    </Form>
</template>

<style scoped>
.login-form {
    animation: fadeIn 0.5s ease-in-out;

}

.login-input {
    transition: all 0.2s ease-in-out;
}

.animation-delay {
    animation-delay: 0.1s;
}

.checkbox {
    transition: transform 0.2s ease-in-out;
}

.text-link {
    transition: color 0.2s ease-in-out;
}

.hover\:text-link:hover {
    color: #3b82f6; 
    color: var(--tw-text-opacity) #3b82f6; 
}

@media (prefers-reduced-motion: reduce) {
    .login-form {
        animation: none;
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