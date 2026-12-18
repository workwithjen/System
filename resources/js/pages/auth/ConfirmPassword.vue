<script setup lang="ts">
import { Form, Head } from '@inertiajs/vue3';
import InputError from '@/components/InputError.vue';
import PasswordInput from '@/components/PasswordInput.vue';
import { Button } from '@/components/ui/button';
import { Label } from '@/components/ui/label';
import { Spinner } from '@/components/ui/spinner';
import { store } from '@/routes/password/confirm';
import {
    index as confirmOptions,
    store as confirmStore,
} from '@/actions/Laravel/Passkeys/Http/Controllers/PasskeyConfirmationController';
import PasskeyVerify from '@/components/PasskeyVerify.vue';

defineOptions({
    layout: {
        title: 'Confirm password',
        description:
            'This is a secure area of the application. Please confirm your password before continuing.',
    },
});
</script>

<template>
    <Head title="Confirm password" />

    <div
        class="mx-auto w-full max-w-md space-y-6 rounded-2xl border border-sky-100 bg-white p-6 shadow-lg shadow-sky-100/60 sm:p-8"
    >
        <PasskeyVerify
            :routes="{
                options: confirmOptions(),
                submit: confirmStore(),
            }"
            label="Confirm with passkey"
            loading-label="Confirming..."
            separator="Or confirm with password"
            class="[&_[role=separator]]:text-sky-700 [&_[role=separator]]:before:bg-sky-200 [&_[role=separator]]:after:bg-sky-200"
        />

        <Form
            v-bind="store.form()"
            reset-on-success
            v-slot="{ errors, processing }"
        >
            <div class="space-y-6">
                <div class="grid gap-2">
                    <Label
                        htmlFor="password"
                        class="text-sm font-semibold text-slate-800"
                    >
                        Password
                    </Label>
                    <PasswordInput
                        id="password"
                        name="password"
                        class="mt-1 block w-full rounded-lg border-sky-200 px-3 py-2.5 text-slate-900 transition focus:border-[#0ea5e9] focus:ring-2 focus:ring-[#0ea5e9]/20"
                        required
                        autocomplete="current-password"
                        autofocus
                    />

                    <InputError
                        :message="errors.password"
                        class="text-sm text-red-600"
                    />
                </div>

                <div class="flex items-center">
                    <Button
                        class="w-full cursor-pointer rounded-lg bg-[#0ea5e9] py-2.5 font-semibold text-white shadow-md shadow-sky-200 transition hover:bg-sky-600 hover:shadow-lg focus-visible:ring-2 focus-visible:ring-[#0ea5e9] focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-60"
                        :disabled="processing"
                        data-test="confirm-password-button"
                    >
                        <Spinner v-if="processing" class="text-white" />
                        Confirm password
                    </Button>
                </div>
            </div>
        </Form>
    </div>
</template>
