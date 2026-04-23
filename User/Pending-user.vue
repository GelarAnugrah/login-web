<template>
    <div class="space-y-8">

        <header class="flex flex-col gap-2">
            <h2 class="text-[#111418] dark:text-white text-3xl font-extrabold tracking-tight">
                Selamat Datang di Portal Keanggotaan APBISDI
            </h2>
            <p class="text-[#617589] dark:text-gray-400 text-lg">
                Pantau status pendaftaran anggota Anda di sini secara real-time.
            </p>
        </header>

        <div
            class="bg-white dark:bg-[#1a2632] rounded-xl shadow-sm border border-gray-100 dark:border-gray-800 overflow-hidden flex flex-col md:flex-row items-stretch">
            <div class="p-8 flex-1 space-y-4">
                <div
                    class="inline-flex items-center gap-2 px-3 py-1 bg-amber-50 dark:bg-amber-900/20 text-amber-600 dark:text-amber-400 rounded-full text-xs font-bold uppercase tracking-wider">
                    <span class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
                    Status: Menunggu Verifikasi Admin
                </div>

                <div class="space-y-2">
                    <h3 class="text-xl font-bold text-[#111418] dark:text-white">
                        Dokumen Anda sedang dalam antrean peninjauan
                    </h3>
                    <p class="text-[#617589] dark:text-gray-400 leading-relaxed">
                        Data yang Anda kirimkan telah tersimpan dengan aman di sistem kami. Saat ini, tim pengurus
                        APBISDI sedang melakukan verifikasi manual terhadap dokumen dan NIDN Anda untuk memastikan
                        keaslian data keanggotaan.
                    </p>
                </div>
            </div>

            <div
                class="w-full md:w-64 bg-primary/5 dark:bg-primary/10 flex items-center justify-center p-8 border-l border-gray-50 dark:border-gray-800">
                <div class="relative">
                    <span class="material-symbols-outlined text-8xl text-primary opacity-20">verified_user</span>
                    <span
                        class="material-symbols-outlined text-6xl text-primary absolute inset-0 flex items-center justify-center">pending_actions</span>
                </div>
            </div>
        </div>

        <div
            class="bg-white dark:bg-[#1a2632] rounded-xl shadow-sm border border-gray-100 dark:border-gray-800 py-12 px-8">
            <div class="flex flex-col items-center max-w-2xl mx-auto text-center gap-6">
                <div class="w-20 h-20 bg-primary/10 rounded-full flex items-center justify-center text-primary">
                    <span class="material-symbols-outlined text-4xl">schedule</span>
                </div>

                <div class="space-y-3">
                    <h3 class="text-2xl font-bold text-[#111418] dark:text-white">
                        Verifikasi Sedang Berlangsung
                    </h3>
                    <p class="text-[#617589] dark:text-gray-400 text-base leading-relaxed">
                        Terima kasih telah melengkapi profil. Tim kami sedang meninjau dokumen Anda secara manual.
                        Proses ini biasanya memakan waktu
                        <span class="font-bold text-primary">1-5 hari kerja</span>.
                        Anda akan menerima notifikasi melalui email segera setelah akun Anda aktif.
                    </p>
                </div>
            </div>
        </div>

    </div>
</template>
