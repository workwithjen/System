<script setup lang="ts">
import { Form, Head, setLayoutProps } from '@inertiajs/vue3';
import { computed, ref, watchEffect } from 'vue';
import InputError from '@/components/InputError.vue';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import {
    InputOTP,
    InputOTPGroup,
    InputOTPSlot,
} from '@/components/ui/input-otp';
import { store } from '@/routes/two-factor/login';
import type { TwoFactorConfigContent } from '@/types';

const showRecoveryInput = ref<boolean>(false);
const code = ref<string>('');

const authConfigContent = computed<TwoFactorConfigContent>(() => {
    if (showRecoveryInput.value) {
        return {
            title: 'Recovery code',
            description:
                'Please confirm access to your account by entering one of your emergency recovery codes.',
            buttonText: 'login using an authentication code',
        };
    }

    return {
        title: 'Authentication code',
        description:
            'Enter the authentication code provided by your authenticator application.',
        buttonText: 'login using a recovery code',
    };
});

watchEffect(() => {
    setLayoutProps({
        title: authConfigContent.value.title,
        description: authConfigContent.value.description,
    });
});

const toggleRecoveryMode = (clearErrors: () => void): void => {
    showRecoveryInput.value = !showRecoveryInput.value;
    clearErrors();
    code.value = '';
};
</script>

<template>
    <Head title="Two-factor authentication" />

    <div
        class="space-y-6 rounded-2xl border border-sky-100 bg-white/90 p-5 shadow-lg shadow-sky-900/5 backdrop-blur-sm sm:p-6 dark:border-sky-900/50 dark:bg-slate-950/70"
    >
        <template v-if="!showRecoveryInput">
            <Form
                v-bind="store.form()"
                class="space-y-5"
                reset-on-error
                @error="code = ''"
                #default="{ errors, processing, clearErrors }"
            >
                <input type="hidden" name="code" :value="code" />
                <div
                    class="flex flex-col items-center justify-center space-y-4 text-center"
                >
                    <div
                        class="flex w-full items-center justify-center rounded-xl border border-sky-100 bg-sky-50/70 px-3 py-5 dark:border-sky-900/40 dark:bg-sky-950/20"
                    >
                        <InputOTP
                            id="otp"
                            v-model="code"
                            :maxlength="6"
                            :disabled="processing"
                            autofocus
                            class="[&_input]:border-sky-200 [&_input]:focus:border-sky-500 [&_input]:focus:ring-sky-500/20"
                        >
                            <InputOTPGroup class="gap-2">
                                <InputOTPSlot
                                    v-for="index in 6"
                                    :key="index"
                                    :index="index - 1"
                                    class="h-12 w-10 rounded-lg border-sky-200 text-lg font-semibold text-slate-800 shadow-sm transition focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20 dark:border-sky-800 dark:text-slate-100"
                                />
                            </InputOTPGroup>
                        </InputOTP>
                    </div>
                    <InputError :message="errors.code" />
                </div>
                <Button
                    type="submit"
                    class="h-11 w-full rounded-lg bg-[#0ea5e9] font-semibold text-white shadow-md shadow-sky-500/20 transition hover:bg-sky-600 focus-visible:ring-2 focus-visible:ring-sky-500 focus-visible:ring-offset-2"
                    :disabled="processing"
                >
                    Continue
                </Button>
                <div class="text-center text-sm text-muted-foreground">
                    <span>or you can </span>
                    <button
                        type="button"
                        class="font-medium text-sky-600 underline decoration-sky-300 underline-offset-4 transition-colors duration-200 hover:text-sky-700 hover:decoration-sky-600 dark:text-sky-400 dark:decoration-sky-700 dark:hover:text-sky-300"
                        @click="() => toggleRecoveryMode(clearErrors)"
                    >
                        {{ authConfigContent.buttonText }}
                    </button>
                </div>
            </Form>
        </template>

        <template v-else>
            <Form
                v-bind="store.form()"
                class="space-y-5"
                reset-on-error
                #default="{ errors, processing, clearErrors }"
            >
                <Input
                    name="recovery_code"
                    type="text"
                    placeholder="Enter recovery code"
                    v-focus
                    required
                    class="h-11 border-sky-200 bg-white text-slate-900 transition focus-visible:border-sky-500 focus-visible:ring-sky-500/20 dark:border-sky-800 dark:bg-slate-950 dark:text-slate-100"
                />
                <InputError :message="errors.recovery_code" />
                <Button
                    type="submit"
                    class="h-11 w-full rounded-lg bg-[#0ea5e9] font-semibold text-white shadow-md shadow-sky-500/20 transition hover:bg-sky-600 focus-visible:ring-2 focus-visible:ring-sky-500 focus-visible:ring-offset-2"
                    :disabled="processing"
                >
                    Continue
                </Button>

                <div class="text-center text-sm text-muted-foreground">
                    <span>or you can </span>
                    <button
                        type="button"
                        class="font-medium text-sky-600 underline decoration-sky-300 underline-offset-4 transition-colors duration-200 hover:text-sky-700 hover:decoration-sky-600 dark:text-sky-400 dark:decoration-sky-700 dark:hover:text-sky-300"
                        @click="() => toggleRecoveryMode(clearErrors)"
                    >
                        {{ authConfigContent.buttonText }}
                    </button>
                </div>
            </Form>
        </template>
    </div>
</template>
