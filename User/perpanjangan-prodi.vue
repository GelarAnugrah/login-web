<template>
<div class="w-full bg-white dark:bg-slate-800 rounded-2xl shadow-xl border border-slate-200 dark:border-slate-700 overflow-hidden">
    <div class="p-6 sm:p-8">
        <div class="rounded-xl bg-blue-50 dark:bg-blue-900/20 border border-blue-100 dark:border-blue-800/50 p-5 sm:p-6 mb-8">
            <h3 class="flex items-center gap-2 text-base font-bold text-blue-800 dark:text-blue-300 mb-2">
                <span class="material-symbols-outlined">info</span>
                Prosedur Perpanjangan Keanggotaan Program Studi APBISDI
            </h3>
            <ul class="flex flex-col gap-3 text-sm text-slate-700 dark:text-slate-300">
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Biaya Perpanjangan</strong> sebesar <span class="font-bold text-slate-900 dark:text-white">Rp 1.000.000,-</span> (Satu Juta Rupiah) untuk masa keanggotaan 1 tahun
                    </span>
                </li>
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Biaya ditransfer</strong> ke <span class="font-bold text-slate-900 dark:text-white">Bank BRI</span> Nomor Rekening <span class="font-bold text-slate-900 dark:text-white">416401140622564</span> a.n APBISDI
                    </span>
                </li>
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Bukti transfer</strong> di upload pada halaman ini
                    </span>
                </li>
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Harap mengisi</strong> lengkap data Registrasi
                    </span>
                </li>
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Informasi</strong> tentang kartu keanggotaan dan kuitansi biaya perpanjangan akan dikirimkan melalui email yang sudah di daftarkan maksimal 5 hari setelah perpanjangan
                    </span>
                </li>
                <li class="flex gap-3 items-start">
                    <span class="mt-1.5 size-1.5 rounded-full bg-blue-500 flex-shrink-0"></span>
                    <span>
                        <strong>Masa keanggotaan</strong> yang sudah di perpanjang dapat dilihat di kartu keanggotaan institusi digital yang terdapat pada web <a class="text-primary hover:text-primary-dark underline decoration-primary/30 underline-offset-2" href="https://Apbisdi.com" target="_blank">Apbisdi.com</a> pada menu beranda keanggotaan institusi.
                    </span>
                </li>
            </ul>
        </div>
        <form action="#" class="flex flex-col gap-8">
            <div class="flex flex-col gap-6">
                <label class="flex flex-col flex-1">
                    <p class="text-slate-900 dark:text-slate-200 text-sm font-semibold leading-normal pb-2">Nomor APBISDI</p>
                    <div class="relative">
                        <span class="material-symbols-outlined absolute left-4 top-1/2 -translate-y-1/2 text-slate-400 text-[20px]">badge</span>
                        <input class="w-full rounded-lg border border-slate-300 dark:border-slate-600 bg-slate-50 dark:bg-slate-900 text-slate-900 dark:text-white focus:border-primary focus:ring-primary h-12 pl-12 pr-4 text-base placeholder:text-slate-400 transition-colors" placeholder="Masukkan Nomor APBISDI" type="text"/>
                    </div>
                </label>
            </div>
            <div class="pt-6 border-t border-slate-100 dark:border-slate-700">
                <div class="flex flex-col sm:flex-row gap-4">
                    <button type="submit" class="flex-1 h-12 rounded-lg bg-blue-600 text-white font-bold
                       flex items-center justify-center gap-2
                       hover:bg-blue-700 transition shadow-lg">
                                Submit
                                <span class="material-symbols-outlined">arrow_forward</span>
                            </button>
                </div>
            </div>
            <div class="bg-slate-50 dark:bg-slate-900/50 rounded-xl p-5 border border-slate-100 dark:border-slate-700/50">
                <p class="text-center text-sm text-slate-500 dark:text-slate-400 font-medium mb-4">
                    Jika ada keluhan, kritik dan saran. Dapat menghubungi Sekretariat apbisdi Pusat.
                </p>
                <div class="flex flex-col md:flex-row items-center justify-center gap-4 md:gap-8">
                    <div class="flex flex-col items-center text-center">
                        <span class="text-xs text-slate-400 uppercase font-bold tracking-wider mb-1">Nomor Hp</span>
                        <div class="flex items-center gap-2 text-slate-700 dark:text-slate-200 font-semibold text-sm">
                            <span class="material-symbols-outlined text-primary text-[18px]">call</span>
                            <span>+62 812-2272-0568</span>
                        </div>
                    </div>
                    <div class="hidden md:block w-px h-8 bg-slate-200 dark:bg-slate-700"></div>
                    <div class="flex flex-col items-center text-center">
                        <span class="text-xs text-slate-400 uppercase font-bold tracking-wider mb-1">Email</span>
                        <div class="flex items-center gap-2 text-slate-700 dark:text-slate-200 font-semibold text-sm">
                            <span class="material-symbols-outlined text-primary text-[18px]">mail</span>
                            <span>admin@apbisdi.id</span>
                        </div>
                    </div>
                </div>
            </div>
        </form>
    </div>
</div>
</template>
