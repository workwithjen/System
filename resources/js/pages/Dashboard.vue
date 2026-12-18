<script setup lang="ts">
import { Head } from '@inertiajs/vue3';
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

                <article
                    class="rounded-2xl bg-[#0ea5e9] p-6 text-white shadow-lg shadow-sky-200"
                >
                    <p class="text-sm font-medium text-sky-100">Account</p>
                    <p class="mt-3 text-2xl font-bold">All systems go</p>
                </article>
            </section>
        </div>
    </main>
</template>
