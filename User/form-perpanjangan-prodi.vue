<template>
    <div :class="{ 'dark': isDark }"
        class="min-h-screen transition-colors duration-200 bg-slate-50 dark:bg-[#0f172a] font-sans text-slate-900 dark:text-slate-100">

        <main class=" max-w-7xl mx-auto px-4 py-0 space-y-5">
            <section
                class="bg-white dark:bg-[#1e293b] rounded-xl shadow-sm border border-slate-200 dark:border-slate-800 overflow-hidden ">
                <div class="px-6 py-4 border-b border-slate-100 dark:border-slate-800
         flex items-center gap-2">
                    <span class="material-symbols-rounded text-[#6366f1]">
                        assignment
                    </span>

                    <h2 class="font-semibold text-lg">
                        Prosedur Perpanjangan Anggota Institusi
                    </h2>
                </div>

                <div class="p-6 space-y-4">
                    <div class="grid md:grid-cols-2 gap-6">
                        <div>
                            <ol class="space-y-3 text-sm">
                                <li class="flex gap-3">
                                </li>
                                <li class="flex gap-3">
                                    <span
                                        class="flex-shrink-0 w-2 h-6  flex items-center justify-center font-semibold">1.</span>
                                    <span>Biaya perpanjangan sebesar <strong class="text-slate-900 dark:text-white">Rp
                                            1.000.000,- </strong> (Satu Juta Rupiah) untuk masa keanggotaan 1
                                        tahun</span>
                                </li>
                                <li class="flex gap-3">
                                    <span
                                        class="flex-shrink-0 w-2 h-6  flex items-center justify-center font-semibold">2.</span>
                                    <span>Biaya ditransfer ke Bank BRI, Nomor Rekening <strong
                                            class="text-slate-900 dark:text-white"> 416401140622564 </strong> (A.N
                                        APBISDI).</span>
                                </li>
                                <li class="flex gap-3">
                                    <span
                                        class="flex-shrink-0 w-2 h-6  flex items-center justify-center font-semibold">3.</span>
                                    <span>Bukti transfer di upload pada halaman ini</span>
                                </li>
                                <li class="flex gap-3">
                                    <span
                                        class="flex-shrink-0 w-2 h-6  flex items-center justify-center font-semibold">4.</span>
                                    <span>Harap mengisi lengkap data Registrasi</span>
                                </li>
                                <li class="flex gap-3">
                                    <span
                                        class="flex-shrink-0 w-2 h-6  flex items-center justify-center font-semibold">5.</span>
                                    <span>Setelah verifikasi pembayaran, kartu anggota institusi dapat diperbarui dan
                                        diunduh kembali melalui akun masing-masing</span>
                                </li>
                            </ol>
                        </div>
                        <div class="flex justify-end">
                            <div class=" dark:bg-slate-800/50 p-11 rounded-lg">
                                <h3 class="text-sm text-slate-900 dark:text-white mb-2">
                                    Untuk pertanyaan lebih lanjut terkait keanggotaan APBISDI, silakan
                                    menghubungi Sekretariat APBISDI PUSAT:
                                </h3>

                                <div class="space-y-2 text-sm text-slate-600 dark:text-slate-400">
                                    <div class="flex items-center gap-2 font-semibold">
                                        <span>📧 admin@apbisdi.id</span>
                                    </div>
                                    <div class="flex items-center gap-2 font-semibold">
                                        <span>📞 +62 812-2272-0568</span>
                                    </div>
                                </div>
                            </div>
                        </div>


                    </div>
                </div>
            </section>

            <div class="bg-white dark:bg-[#1e293b]
         rounded-xl shadow-sm
         border border-slate-200 dark:border-slate-800
         overflow-hidden">

                <div class="px-6 py-4
           border-b border-slate-100 dark:border-slate-800
           flex items-center gap-2">
                    <span class="material-symbols-rounded text-[#6366f1]">
                        badge
                    </span>
                    <h2 class="font-semibold text-lg">
                        Data Keanggotaan APBISDI
                    </h2>
                </div>

                <!-- CONTENT -->
                <div class="p-6 space-y-2 text-sm">
                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Nomor APBISDI
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium">
                            {{ member.no_apbisdi }}
                        </span>
                    </div>

                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Nama Institusi
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium">
                            {{ member.nama_institusi }}
                        </span>
                    </div>

                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Alamat Institusi
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium">
                            {{ member.alamat_institusi }}
                        </span>
                    </div>

                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Provinsi
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium">
                            {{ member.provinsi }}
                        </span>
                    </div>
                    
                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Akreditasi
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium">
                            {{ member.akreditasi }}
                        </span>
                    </div>

                    <div class="flex">
                        <span class="w-40 text-slate-600 dark:text-slate-400">
                            Masa Berlaku
                        </span>
                        <span class="px-2">:</span>
                        <span class="font-medium text-amber-600 dark:text-amber-400">
                            {{ member.expiry_date }}
                        </span>
                    </div>
                </div>
            </div>


            <form @submit.prevent="handleSubmit" class="space-y-8">

                <div class="bg-white dark:bg-[#1e293b] rounded-xl shadow-sm
             border border-slate-200 dark:border-slate-800 overflow-hidden">
                    <div class="p-6 bg-slate-50/50 dark:bg-slate-800/50
               border-b border-slate-100 dark:border-slate-800">
                        <h2 class="font-bold flex items-center gap-2">
                            <span class="material-symbols-rounded text-[#6366f1]">payments</span>
                            <span>Bukti Pembayaran</span>
                        </h2>
                    </div>

                    <div class="p-6">
                        <label class="block mb-4">
                            <span class="text-sm font-medium text-slate-700 dark:text-slate-300">
                                Unggah Bukti Pembayaran <span class="text-red-500">*</span>
                            </span>

                            <div @click="triggerFileUpload" @dragover.prevent="isDragging = true"
                                @dragleave.prevent="isDragging = false" @drop.prevent="handleDrop" :class="[
                                    'mt-2 flex justify-center px-6 pt-5 pb-6 border-2 border-dashed rounded-lg transition-colors cursor-pointer',
                                    isDragging
                                        ? 'border-[#6366f1] bg-indigo-50/50'
                                        : 'border-slate-300 hover:border-[#6366f1]'
                                ]">
                                <div class="space-y-1 text-center">
                                    <span class="material-symbols-rounded text-4xl"
                                        :class="isFileSelected ? 'text-green-500' : 'text-slate-400'">
                                        {{ isFileSelected ? 'task' : 'cloud_upload' }}
                                    </span>

                                    <div class="flex text-sm text-slate-600 justify-center">
                                        <span class="font-medium text-[#6366f1]">Upload a file</span>
                                        <p class="pl-1">{{ fileNameLabel }}</p>
                                    </div>

                                    <p class="text-xs text-slate-500">PNG, JPG, PDF up to 5MB</p>
                                </div>

                                <input type="file" class="sr-only" accept=".png,.jpg,.jpeg,.pdf"
                                    @change="handleFileChange" />
                            </div>
                        </label>
                    </div>
                </div>

                <div v-if="submitError" class="p-4 rounded-lg bg-red-50 text-red-700 text-sm
             flex items-center gap-2">
                    <span class="material-symbols-rounded">warning</span>
                    {{ submitError }}
                </div>


                <div class="flex flex-col-reverse sm:flex-row gap-4 pt-6">

                    <button type="submit" class="flex-[2] px-6 py-3 bg-[#6366f1] text-white
               font-bold rounded-lg shadow-lg hover:bg-indigo-700
               active:scale-[0.98] transition-all
               flex items-center justify-center gap-2">
                        <span class="material-symbols-rounded">check_circle</span>
                        Submit Perpanjangan Keanggotaan
                    </button>
                </div>

            </form>
        </main>
    </div>
</template>

<script setup>
import Logo from '../assets/logoapbisdi2.png'
import { ref, reactive } from 'vue'

const institutions = ref([
    {
        institution_id: "INS-001",
        name: "Universitas ABC",
        status: "active",
        expired_at: "2026-03-10",
    },
    {
        institution_id: "INS-002",
        name: "PT XYZ Indonesia",
        status: "expired",
        expired_at: "2024-12-31",
    },
]);

const selectedInstitution = ref(null);

const handleInstitutionChange = () => {
    console.log("Selected:", selectedInstitution.value);
};




const member = ref({
    no_apbisdi: "AP-16.00423",
    nama_institusi: "Institut Teknologi Bandung",
    alamat_institusi: "Jl. Ganesha No.10, Bandung, Jawa Barat",
    provinsi: "Jawa Barat",
    akreditasi: "A",
    full_name: "Aswin Rosadi, S.Kom., M.T.",
    expiry_date: "2024-07-28"
});

const fileInput = ref(null)
const paymentFile = ref(null)
const isFileSelected = ref(false)
const isDragging = ref(false)
const fileNameLabel = ref('or drag and drop')
const submitError = ref('')

const triggerFileUpload = () => {
    fileInput.value?.click()
}

const handleFileChange = (e) => {
    const file = e.target.files[0]
    processFile(file)
}

const handleDrop = (e) => {
    isDragging.value = false
    const file = e.dataTransfer.files[0]
    processFile(file)
}

const processFile = (file) => {
    if (!file) {
        paymentFile.value = null
        isFileSelected.value = false
        fileNameLabel.value = 'or drag and drop'
        return
    }

    paymentFile.value = file
    isFileSelected.value = true
    fileNameLabel.value = `Selected: ${file.name}`
}

/* ================= SUBMIT ================= */
const handleSubmit = () => {
    submitError.value = ''

    if (!paymentFile.value) {
        submitError.value = 'Silakan unggah bukti pembayaran.'
        return
    }

    alert('Form Submitted!')
    console.log('DATA:', {
        institution: selectedInstitution.value,
        file: paymentFile.value
    })
}


</script>


