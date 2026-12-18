<script setup lang="ts">
import { Form, Head, usePage } from '@inertiajs/vue3';
import { Link } from '@inertiajs/vue3';
import { computed } from 'vue';
import ProfileController from '@/actions/App/Http/Controllers/Settings/ProfileController';
import DeleteUser from '@/components/DeleteUser.vue';
import Heading from '@/components/Heading.vue';
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Label } from '@/components/ui/label';
import { edit } from '@/routes/profile';
import { send } from '@/routes/verification';
import SecurityController from '@/actions/App/Http/Controllers/Settings/SecurityController';
import PasswordInput from '@/components/PasswordInput.vue';

defineOptions({
    layout: {
        breadcrumbs: [
            {
                title: 'Profile settings',
                href: edit(),
            },
        ],
    },
});

const page = usePage();
const user = computed(() => page.props.auth.user);
const passwordRules = computed(() => page.props.passwordRules as string);
</script>

<template>
    <Head title="Profile settings" />

    <h1 class="sr-only">Profile settings</h1>

    <div class="flex flex-col space-y-6 rounded-2xl border border-sky-100 bg-white p-6 shadow-lg shadow-sky-100/40">
        <Heading
            variant="small"
            title="Profile"
            description="Update your name and email address"
        />

        <Form
            v-bind="ProfileController.update.form()"
            class="space-y-6"
            v-slot="{ errors, processing, recentlySuccessful }"
        >
            <div class="grid gap-2">
                <Label for="name">Name</Label>
                <Input
                    id="name"
                    class="mt-1 h-11 block w-full rounded-xl border-slate-300 px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                    name="name"
                    :default-value="user.name"
                    required
                    autocomplete="name"
                    placeholder="Full name"
                />
                <InputError class="mt-2" :message="errors.name" />
            </div>

            <div class="grid gap-2">
                <Label for="email">Email address</Label>
                <Input
                    id="email"
                    type="email"
                    class="mt-1 h-11 block w-full rounded-xl border-slate-300 px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                    name="email"
                    :default-value="user.email"
                    required
                    autocomplete="username"
                    placeholder="Email address"
                />
                <InputError class="mt-2" :message="errors.email" />
            </div>

            <div v-if="page.props.mustVerifyEmail && !user.email_verified_at">
                <p class="-mt-4 text-sm text-muted-foreground">
                    Your email address is unverified.
                    <Link
                        :href="send()"
                        as="button"
                        class="text-foreground underline decoration-neutral-300 underline-offset-4 transition-colors duration-300 ease-out hover:decoration-current! dark:decoration-neutral-500"
                    >
                        Click here to re-send the verification email.
                    </Link>
                </p>

                <div
                    v-if="page.props.status === 'verification-link-sent'"
                    class="mt-2 text-sm font-medium text-green-600"
                >
                    A new verification link has been sent to your email address.
                </div>
            </div>

            <div class="flex items-center gap-4">
                <Button
                    type="submit"
                    :disabled="processing"
                    data-test="update-profile-button"
                    class="h-11 rounded-xl bg-[#0ea5e9] px-5 font-semibold text-white shadow-md shadow-[#0ea5e9]/20 hover:bg-[#0284c7]"
                >
                    {{ processing ? 'Saving...' : 'Save' }}
                </Button>
                <p
                    v-if="recentlySuccessful"
                    class="text-sm font-medium text-sky-700"
                    role="status"
                >
                    Profile updated.
                </p>
            </div>
        </Form>
    </div>

    <div class="space-y-6 rounded-2xl border border-sky-100 bg-white p-6 shadow-lg shadow-sky-100/40">
        <Heading
            variant="small"
            title="Update password"
            description="Change the password you use to sign in"
        />

        <Form
            v-bind="SecurityController.update.form()"
            :options="{ preserveScroll: true }"
            reset-on-success
            :reset-on-error="[
                'current_password',
                'password',
                'password_confirmation',
            ]"
            class="space-y-6"
            v-slot="{ errors, processing, recentlySuccessful }"
        >
            <div class="grid gap-2">
                <Label for="current_password" class="text-sm font-semibold text-slate-800">
                    Current password
                </Label>
                <PasswordInput
                    id="current_password"
                    name="current_password"
                    required
                    autocomplete="current-password"
                    placeholder="Enter your current password"
                    class="h-11 rounded-xl border-slate-300 px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />
                <InputError :message="errors.current_password" />
            </div>

            <div class="grid gap-2">
                <Label for="password" class="text-sm font-semibold text-slate-800">
                    New password
                </Label>
                <PasswordInput
                    id="password"
                    name="password"
                    required
                    autocomplete="new-password"
                    placeholder="Enter a new password"
                    :passwordrules="passwordRules"
                    class="h-11 rounded-xl border-slate-300 px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />
                <InputError :message="errors.password" />
            </div>

            <div class="grid gap-2">
                <Label for="password_confirmation" class="text-sm font-semibold text-slate-800">
                    Confirm password
                </Label>
                <PasswordInput
                    id="password_confirmation"
                    name="password_confirmation"
                    required
                    autocomplete="new-password"
                    placeholder="Confirm your new password"
                    :passwordrules="passwordRules"
                    class="h-11 rounded-xl border-slate-300 px-4 shadow-sm transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                />
                <InputError :message="errors.password_confirmation" />
            </div>

            <div class="flex items-center gap-4">
                <Button
                    type="submit"
                    :disabled="processing"
                    data-test="update-password-button"
                    class="h-11 rounded-xl bg-[#0ea5e9] px-5 font-semibold text-white shadow-md shadow-[#0ea5e9]/20 hover:bg-[#0284c7]"
                >
                    {{ processing ? 'Updating...' : 'Update password' }}
                </Button>
                <p
                    v-if="recentlySuccessful"
                    class="text-sm font-medium text-sky-700"
                    role="status"
                >
                    Password updated.
                </p>
            </div>
        </Form>
    </div>

    <DeleteUser />
</template>