<template>
  <div class="max-w-7xl mx-auto">
    <div class="mb-10 text-center lg:text-left">
      <div
        class="hidden lg:flex items-center gap-3 text-amber-600 dark:text-amber-500 bg-amber-50 dark:bg-amber-900/20 px-4 py-2 rounded-full border border-amber-200/50 dark:border-amber-800/50">
        <span class="material-symbols-outlined text-sm">warning</span>
        <p class="text-xs font-semibold uppercase tracking-wider">
          Lengkapi Profil Anda Untuk Mengakses Dashboard
        </p>
      </div>

      <h2 class="text-3xl font-bold text-slate-900 dark:text-white mb-2 tracking-tight">
        Lengkapi Profil Keanggotaan
      </h2>
      <p class="text-slate-500 dark:text-slate-400 text-lg max-w-2xl">
        Selamat datang! Silakan lengkapi data wajib berikut agar akun Anda
        dapat diverifikasi dan diaktifkan oleh admin kami.
      </p>
    </div>
    <div
      class="bg-card-light dark:bg-card-dark border border-slate-200 dark:border-slate-800 shadow-xl shadow-slate-200/50 dark:shadow-none rounded-3xl overflow-hidden">
      <form class="p-8 lg:p-12 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-8">

          <div class="col-span-1">
            <label class="block text-sm font-bold text-slate-700 dark:text-slate-300 mb-2.5" for="nama">Nama
              Lengkap</label>
            <input
              class="w-full px-5 py-4 bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-2xl focus:ring-4 focus:ring-primary/10 focus:border-primary transition-all text-slate-900 dark:text-slate-100 placeholder:text-slate-400 font-medium"
              id="nama" type="text" autocomplete="new-password" placeholder="Masukkan nama sesuai identitas" />
          </div>
          <div class="col-span-1">
            <label class="block text-sm font-bold text-slate-700 dark:text-slate-300 mb-2.5" for="nidn">Provinsi
            </label>
            <input
              class="w-full px-5 py-4 bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-2xl focus:ring-4 focus:ring-primary/10 focus:border-primary transition-all text-slate-900 dark:text-slate-100 placeholder:text-slate-400 font-medium"
              id="provinsi" placeholder="Provinsi Anda" type="text" />
          </div>
          <div class="col-span-1">
            <label class="block text-sm font-bold text-slate-700 dark:text-slate-300 mb-2.5" for="email">Email</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-5 flex items-center pointer-events-none text-slate-400">
              </div>
              <input class="w-full pl-4 pr-5 py-4
         bg-slate-50 dark:bg-slate-900/50
         border border-slate-200 dark:border-slate-700
         rounded-2xl
         focus:ring-4 focus:ring-primary/10 focus:border-primary
         transition-all
         text-slate-900 dark:text-slate-100
         font-medium" id="email" type="email" placeholder="wildam@gmail.com" />

            </div>
          </div>
          <div class="col-span-1">
            <label class="block text-sm font-bold text-slate-700 dark:text-slate-300 mb-2.5" for="whatsapp">Nomor
              WhatsApp</label>
            <div class="relative">
              <div class="absolute inset-y-0 left-0 pl-5 flex items-center pointer-events-none text-slate-400">
                <span class="material-symbols-outlined text-[20px]">phone_iphone</span>
              </div>
              <input
                class="w-full pl-12 pr-5 py-4 bg-slate-50 dark:bg-slate-900/50 border border-slate-200 dark:border-slate-700 rounded-2xl focus:ring-4 focus:ring-primary/10 focus:border-primary transition-all text-slate-900 dark:text-slate-100 placeholder:text-slate-400 font-medium"
                id="whatsapp" placeholder="Contoh: 08123456789" type="tel" />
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
                        SIMPAN &amp; SELESAIKAN PENDAFTARAN
                    </button>
                </div>
            </form>

        <div class="pt-8 flex flex-col items-center">
          <div class="flex items-center gap-2 mt-6 text-slate-400 dark:text-slate-600">
            <span class="material-symbols-outlined text-sm">info</span>
            <p class="text-[11px] font-medium tracking-wide">
              FITUR DASHBOARD LAIN AKAN TERBUKA SETELAH PROFIL LENGKAP
            </p>
          </div>
        </div>
      </form>
    </div>
    <footer class="mt-16 pb-12 text-center text-slate-400 dark:text-slate-600 text-sm">
    </footer>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
  const fileInput = ref(null)
const paymentFile = ref(null)
const isFileSelected = ref(false)
const isDragging = ref(false)
const fileNameLabel = ref('')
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

const handleSubmit = () => {
    submitError.value = ''

    if (!paymentFile.value) {
        submitError.value = 'Silakan unggah bukti pembayaran.'
        return
    }

    alert('Perpanjangan Berhasil Diajukan!')
    console.log('DATA:', {
        institution: selectedInstitution.value,
        file: paymentFile.value
    })
}

  </script>
