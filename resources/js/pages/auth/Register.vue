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
        class="mx-auto flex w-full max-w-md flex-col gap-6"
    >
        <div class="grid gap-6">
            <div class="grid gap-2">
                <Label for="name" class="font-medium text-slate-700"
                    >Name</Label
                >
                <Input
                    id="name"
                    class="border-slate-300 transition-colors focus:border-[#0ea5e9] focus:ring-[#0ea5e9]/20"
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

            <div class="grid gap-2">
                <Label for="email" class="font-medium text-slate-700"
                    >Email address</Label
                >
                <Input
                    id="email"
                    class="border-slate-300 transition-colors focus:border-[#0ea5e9] focus:ring-[#0ea5e9]/20"
                    type="email"
                    required
                    :tabindex="2"
                    autocomplete="email"
                    name="email"
                    placeholder="email@example.com"
                />
                <InputError :message="errors.email" />
            </div>

            <div class="grid gap-2">
                <Label for="password" class="font-medium text-slate-700"
                    >Password</Label
                >
                <PasswordInput
                    id="password"
                    class="border-slate-300 transition-colors focus:border-[#0ea5e9] focus:ring-[#0ea5e9]/20"
                    required
                    :tabindex="3"
                    autocomplete="new-password"
                    name="password"
                    placeholder="Password"
                    :passwordrules="passwordRules"
                />
                <InputError :message="errors.password" />
            </div>

            <div class="grid gap-2">
                <Label
                    for="password_confirmation"
                    class="font-medium text-slate-700"
                    >Confirm password</Label
                >
                <PasswordInput
                    id="password_confirmation"
                    class="border-slate-300 transition-colors focus:border-[#0ea5e9] focus:ring-[#0ea5e9]/20"
                    required
                    :tabindex="4"
                    autocomplete="new-password"
                    name="password_confirmation"
                    placeholder="Confirm password"
                    :passwordrules="passwordRules"
                />
                <InputError :message="errors.password_confirmation" />
            </div>

            <Button
                type="submit"
                class="mt-2 w-full bg-[#0ea5e9] font-semibold text-white shadow-lg shadow-[#0ea5e9]/25 transition-all hover:-translate-y-0.5 hover:bg-[#0284c7] hover:shadow-xl hover:shadow-[#0ea5e9]/30 active:translate-y-0"
                tabindex="5"
                :disabled="processing"
                data-test="register-user-button"
            >
                <Spinner v-if="processing" />
                Create account
            </Button>
        </div>

        <div class="text-center text-sm text-muted-foreground">
            Already have an account?
            <TextLink
                :href="login()"
                class="font-semibold text-[#0ea5e9] underline underline-offset-4 transition-colors hover:text-[#0284c7]"
                :tabindex="6"
                >Log in</TextLink
            >
        </div>
    </Form>
</template>
