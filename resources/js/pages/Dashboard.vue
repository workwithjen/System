<script setup lang="ts">
import { Head, Link, usePage } from '@inertiajs/vue3';
import { computed } from 'vue';
import { edit as editProfile } from '@/routes/profile';
import { edit as editSecurity } from '@/routes/security';

const page = usePage();
const user = computed(() => page.props.auth.user);
</script>

<template>
    <Head title="Dashboard" />

    <main class="min-h-screen bg-slate-50 p-6 sm:p-8">
        <div class="mx-auto max-w-5xl">
            <header class="mb-8 border-b border-sky-100 pb-6">
                <p class="mb-1 text-sm font-medium text-[#0ea5e9]">Overview</p>
                <h1 class="text-3xl font-bold tracking-tight text-slate-900">
                    Dashboard
                </h1>
                <p class="mt-2 text-sm text-slate-500">
                    Welcome back, {{ user.name }}.
                </p>
            </header>

            <section class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
                <article
                    class="rounded-2xl border border-sky-100 bg-white p-6 shadow-sm shadow-sky-100"
                >
                    <div
                        class="mb-4 flex h-10 w-10 items-center justify-center rounded-xl bg-[#0ea5e9] text-white"
                    >
                        <svg
                            class="h-5 w-5"
                            viewBox="0 0 24 24"
                            fill="none"
                            stroke="currentColor"
                            stroke-width="2"
                            aria-hidden="true"
                        >
                            <path d="M3 12h18M12 3v18" stroke-linecap="round" />
                        </svg>
                    </div>
                    <h2 class="font-semibold text-slate-900">Welcome</h2>
                    <p class="mt-1 text-sm text-slate-500">
                        Your dashboard is ready.
                    </p>
                </article>

                <article
                    class="rounded-2xl border border-sky-100 bg-gradient-to-br from-white to-sky-50 p-6 shadow-sm shadow-sky-100"
                >
                    <p class="text-sm font-medium text-slate-500">Status</p>
                    <div class="mt-3 flex items-center gap-2">
                        <span
                            class="h-2.5 w-2.5 rounded-full bg-[#0ea5e9]"
                        ></span>
                        <p class="text-lg font-semibold text-slate-900">
                            Active
                        </p>
                    </div>
                </article>

                <Link
                    :href="editProfile()"
                    class="group rounded-2xl bg-[#0ea5e9] p-6 text-white shadow-lg shadow-sky-200 transition hover:-translate-y-0.5 hover:bg-[#0284c7]"
                >
                    <p class="text-sm font-medium text-sky-100">Account</p>
                    <p class="mt-3 text-2xl font-bold">Profile settings</p>
                    <p class="mt-2 text-sm text-sky-100">
                        Update your name and email
                    </p>
                </Link>
            </section>

            <section class="mt-6">
                <Link
                    :href="editSecurity()"
                    class="flex items-center justify-between rounded-2xl border border-sky-100 bg-white p-5 shadow-sm transition hover:border-sky-300 hover:shadow-md"
                >
                    <div>
                        <p class="font-semibold text-slate-900">Security settings</p>
                        <p class="mt-1 text-sm text-slate-500">
                            Change your password or manage account security
                        </p>
                    </div>
                    <span class="text-sm font-semibold text-[#0ea5e9]">
                        Manage
                    </span>
                </Link>
            </section>
        </div>
    </main>
</template>
