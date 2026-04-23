<template>
    <main class="flex-1 overflow-y-auto p-8 bg-slate-50 dark:bg-background-dark">
        <div class="max-w-5xl mx-auto">
            <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-6">
                <div class="flex-1 text-center md:text-left">
                    <h1 class="text-3xl font-extrabold text-slate-900 dark:text-white mb-2">Sertifikat Tanda Keanggotaan
                        Institusi APBISDI</h1>
                    <p class="text-slate-500 dark:text-slate-400 max-w-2xl">Selamat! Anda telah terverifikasi sebagai
                        anggota resmi APBISDI. Berikut adalah sertifikat digital keanggotaan Anda.</p>
                </div>
                <div class="relative inline-block text-left" ref="exportRef">
                    <!-- BUTTON EXPORT -->
                    <button @click="toggle" class="inline-flex items-center justify-center gap-2
             px-6 py-3
             bg-blue-600 hover:bg-blue-700
             text-white
             rounded-xl font-bold
             transition-all
             shadow-lg shadow-blue-600/30
             active:scale-95">
                        <span class="material-symbols-outlined text-xl">file_export</span>
                        <span>Export Sertifikat</span>
                        <span class="material-symbols-outlined text-sm transition-transform duration-200"
                            :class="{ 'rotate-180': isOpen }">
                            expand_more
                        </span>
                    </button>

                    <!-- DROPDOWN -->
                    <transition enter-active-class="transition ease-out duration-150"
                        enter-from-class="opacity-0 scale-95" enter-to-class="opacity-100 scale-100"
                        leave-active-class="transition ease-in duration-100" leave-from-class="opacity-100 scale-100"
                        leave-to-class="opacity-0 scale-95">
                        <div v-if="isOpen" class="absolute right-0 mt-2 w-64
               bg-white dark:bg-sidebar-dark
               border border-slate-200 dark:border-slate-800
               rounded-xl shadow-xl z-50 overflow-hidden py-1">
                            <!-- PDF -->
                            <button @click="exportPDF" class="w-full flex items-center gap-3 px-4 py-3
                 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors text-left">
                                <div class="w-8 h-8 rounded-lg bg-red-100 dark:bg-red-900/30
                   flex items-center justify-center text-red-600">
                                    <span class="material-symbols-outlined text-lg">picture_as_pdf</span>
                                </div>
                                <div>
                                    <p class="text-sm font-semibold text-slate-700 dark:text-slate-200">
                                        Unduh PDF
                                    </p>
                                    <p class="text-[10px] text-slate-400">
                                        Cocok untuk dokumen resmi
                                    </p>
                                </div>
                            </button>

                            <!-- IMAGE -->
                            <button @click="exportImage" class="w-full flex items-center gap-3 px-4 py-3
                 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors text-left">
                                <div class="w-8 h-8 rounded-lg bg-emerald-100 dark:bg-emerald-900/30
                   flex items-center justify-center text-emerald-600">
                                    <span class="material-symbols-outlined text-lg">image</span>
                                </div>
                                <div>
                                    <p class="text-sm font-semibold text-slate-700 dark:text-slate-200">
                                        Unduh Gambar (PNG/JPG)
                                    </p>
                                    <p class="text-[10px] text-slate-400">
                                        Cocok untuk media sosial
                                    </p>
                                </div>
                            </button>

                            <div class="border-t border-slate-100 dark:border-slate-800 my-1"></div>

                            <!-- PRINT -->
                            <button @click="printSertifikat" class="w-full flex items-center gap-3 px-4 py-3
                 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors text-left">
                                <div class="w-8 h-8 rounded-lg bg-slate-100 dark:bg-slate-800
                   flex items-center justify-center text-slate-600 dark:text-slate-400">
                                    <span class="material-symbols-outlined text-lg">print</span>
                                </div>
                                <div>
                                    <p class="text-sm font-semibold text-slate-700 dark:text-slate-200">
                                        Cetak Sertifikat
                                    </p>
                                    <p class="text-[10px] text-slate-400">
                                        Hubungkan ke printer Anda
                                    </p>
                                </div>
                            </button>
                        </div>
                    </transition>
                </div>

            </div>
            <div class="relative group">
                
                <div
                    class="certificate-container bg-white rounded-2xl p-6 md:p-10 border border-slate-200 dark:border-slate-800 overflow-hidden relative">
                    <div
                        class="absolute inset-0 opacity-[0.03] dark:opacity-[0.07] pointer-events-none flex items-center justify-center">
                        <span class="material-icons-round text-[400px]">verified_user</span>
                    </div>
                    <img alt="Sertifikat Keanggotaan APBISDI Preview"
                        class="w-full h-auto rounded-lg shadow-inner border border-slate-100"
                        src="https://lh3.googleusercontent.com/aida-public/AB6AXuCKY-NCDVoc_PZZj4m0v161hGLdiERjelu-AHTgOZGIGYWCgq4XKJPRJfZCokCV1VRF10CwN-ECMYcgzr67_heXQfndHYcIt5_q7LNfNZr0KdAXxkSiPATWlJ7uLJDarplpTNftQQhvj-g7VdsaG_DoHh_ySUfma3XOP8DAeaGB8HKifB2ognc8zbjHluOiMMfFdWRNL1oYtU1uxONnfvRrgy6XEtuuB0NtqbRWNrlbYvX9vZNmy0lLdcYr0FmZ4pRTEFL-AiFACTE" />
                    <div class="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6 text-sm">
                        <div
                            class="p-4 bg-blue-50 dark:bg-blue-900/20 rounded-xl border border-blue-100 dark:border-blue-800/50">
                            <p class="text-blue-500 dark:text-blue-400 font-semibold mb-1">Nomor Anggota</p>
                            <p class="text-slate-800 dark:text-slate-200 font-mono font-bold">REG-2023-99420-ID</p>
                        </div>
                        <div
                            class="p-4 bg-emerald-50 dark:bg-emerald-900/20 rounded-xl border border-emerald-100 dark:border-emerald-800/50">
                            <p class="text-emerald-500 dark:text-emerald-400 font-semibold mb-1">Status Keanggotaan</p>
                            <div class="flex items-center text-slate-800 dark:text-slate-200 font-bold">
                                <span class="w-2 h-2 rounded-full bg-emerald-500 mr-2"></span>
                                Aktif
                            </div>
                        </div>
                        <div
                            class="p-4 bg-amber-50 dark:bg-amber-900/20 rounded-xl border border-amber-100 dark:border-amber-800/50">
                            <p class="text-amber-500 dark:text-amber-400 font-semibold mb-1">Berlaku Hingga</p>
                            <p class="text-slate-800 dark:text-slate-200 font-bold">31 Desember 2024</p>
                        </div>
                    </div>
                </div>
            </div>

        </div>

    </main>

</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const isOpen = ref(false);
const exportRef = ref(null);

function toggle() {
    isOpen.value = !isOpen.value;
}

function close() {
    isOpen.value = false;
}

// CLICK OUTSIDE
function handleClickOutside(e) {
    if (exportRef.value && !exportRef.value.contains(e.target)) {
        close();
    }
}

onMounted(() => {
    document.addEventListener("click", handleClickOutside);
});

onBeforeUnmount(() => {
    document.removeEventListener("click", handleClickOutside);
});

/* ACTIONS (sementara dummy) */
function exportPDF() {
    close();
    alert("Export PDF");
}

function exportImage() {
    close();
    alert("Export Gambar");
}

function printSertifikat() {
    close();
    window.print();
}
</script>
