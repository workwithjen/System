<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import { ref } from 'vue';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { update } from '@/routes/password';

defineOptions({
    layout: {
        title: 'Reset password',
        description: 'Please enter your new password below',
    },
});

const props = defineProps<{
    token: string;
    email: string;
    passwordRules: string;
}>();

const inputEmail = ref(props.email);
</script>

<template>
    <Head title="Reset password" />

    <Form
        v-bind="update.form()"
        :transform="(data) => ({ ...data, token, email })"
        :reset-on-success="['password', 'password_confirmation']"
        v-slot="{ errors, processing }"
        class="mx-auto w-full max-w-md"
    >
        <div
            class="grid gap-6 rounded-2xl border border-sky-100 bg-white p-6 shadow-xl shadow-sky-100/50 sm:p-8"
        >
            <div class="grid gap-2">
                <Label for="email" class="font-semibold text-slate-700"
                    >Email</Label
                >
                <Input
                    id="email"
                    type="email"
                    name="email"
                    autocomplete="email"
                    v-model="inputEmail"
                    class="mt-1 block w-full border-sky-200 bg-sky-50/60 text-slate-600 focus-visible:border-[#0ea5e9] focus-visible:ring-[#0ea5e9]/25"
                    readonly
                />
                <InputError
                    :message="errors.email"
                    class="mt-1 text-[#0ea5e9]"
                />
            </div>

            <div class="grid gap-2">
                <Label for="password" class="font-semibold text-slate-700"
                    >Password</Label
                >
                <PasswordInput
                    id="password"
                    name="password"
                    autocomplete="new-password"
                    class="mt-1 block w-full border-sky-200 focus-visible:border-[#0ea5e9] focus-visible:ring-[#0ea5e9]/25"
                    autofocus
                    placeholder="Password"
                    :passwordrules="passwordRules"
                />
                <InputError :message="errors.password" class="text-[#0ea5e9]" />
            </div>

            <div class="grid gap-2">
                <Label
                    for="password_confirmation"
                    class="font-semibold text-slate-700"
                    >Confirm password</Label
                >
                <PasswordInput
                    id="password_confirmation"
                    name="password_confirmation"
                    autocomplete="new-password"
                    class="mt-1 block w-full border-sky-200 focus-visible:border-[#0ea5e9] focus-visible:ring-[#0ea5e9]/25"
                    placeholder="Confirm password"
                    :passwordrules="passwordRules"
                />
                <InputError
                    :message="errors.password_confirmation"
                    class="text-[#0ea5e9]"
                />
            </div>

            <Button
                type="submit"
                class="mt-2 h-11 w-full bg-[#0ea5e9] font-semibold text-white shadow-md shadow-sky-200 transition hover:bg-sky-600 focus-visible:ring-[#0ea5e9]/40 disabled:opacity-60"
                :disabled="processing"
                data-test="reset-password-button"
            >
                <Spinner v-if="processing" class="mr-2 text-white" />
                Reset password
            </Button>
        </div>
    </Form>
</template>
