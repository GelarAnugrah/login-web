<template>
  <div
    class="bg-blue-700 dark:bg-background-dark min-h-screen flex items-center justify-center font-display"
  >
    <div class="flex h-screen w-full overflow-hidden">
      <div
        class="hidden lg:flex lg:w-1/2 relative bg-primary items-center justify-center p-12 overflow-hidden"
      >
        <div class="absolute inset-0 opacity-10 pointer-events-none">
          <svg height="100%" width="100%" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <pattern
                height="40"
                id="grid"
                patternunits="userSpaceOnUse"
                width="40"
              >
                <path
                  d="M 40 0 L 0 0 0 40"
                  fill="none"
                  stroke="white"
                  stroke-width="1"
                ></path>
              </pattern>
            </defs>
            <rect fill="url(#grid)" height="100%" width="100%"></rect>
          </svg>
        </div>
        <div class="relative z-10 flex flex-col gap-8 max-w-lg">
          <a class="flex items-center gap-3 text-white mt-3">
            <div
              class="text-primary rounded-lg flex items-center justify-center"
            >
              <img :src="Logo" alt="APBISDI" class="mx-auto h-15 w-auto" />
            </div>
            <h2 class="text-2xl font-bold tracking-tight mt-2">APBISDI</h2>
          </a>
          <div class="space-y-4">
            <h1
              class="text-white text-5xl font-black leading-tight tracking-tight"
            >
              Bersama APBISDI, Membangun Standar dan Masa Depan Bisnis Digital
              Indonesia
            </h1>
            <p class="text-white/80 text-lg">
              Daftar Sekarang. Terhubung. Berkembang. Berkontribusi untuk Bisnis
              Digital Indonesia
            </p>
          </div>
          <div
            class="rounded-xl overflow-hidden shadow-2xl bg-white/10 backdrop-blur-sm p-2"
          >
            <div
              class="w-full aspect-video bg-cover bg-center rounded-lg"
              data-alt="Modern university campus building with digital overlay"
              style="
                background-image: url(&quot;https://lh3.googleusercontent.com/aida-public/AB6AXuCX0Uj_tB29hLj7-HEtirRLwip5mB6bM6am52rALW3ilm3c10zke3qMUPg-D9OSb4kmm_RgOE4Pjdkss1cLV9A7lm9ZXTlPORgPBGUESYRaQQmWX9u9SPzohCjbRnbWuGwXQzGZYlUvxwvdwwf1atVW0wfKKImAXNgaiEi0__RE8R-L1luDOyzpspxqZyVpDcwuo70eFdYGLbmEo6Ws36Q7L47X1WW0kVvJA_127wxfWdlvuXgAYq9_n-qlBng6a42kI68aMGopQS8&quot;);
              "
            ></div>
          </div>
        </div>
      </div>
      <!-- Right Side: Registration Form -->
      <div
        class="w-full lg:w-1/2 flex flex-col items-center justify-center p-8 md:p-16 bg-gray-200 dark:bg-background-dark overflow-y-auto"
      >
        <div class="w-full max-w-md space-y-8">
          <!-- Form Header -->
          <div class="flex flex-col gap-2">
            <div class="lg:hidden flex items-center gap-3 text-primary mb-4">
              <svg
                class="size-8"
                fill="none"
                viewbox="0 0 48 48"
                xmlns="http://www.w3.org/2000/svg"
              >
                <path
                  d="M44 4H30.6666V17.3334H17.3334V30.6666H4V44H44V4Z"
                  fill="currentColor"
                ></path>
              </svg>
              <h2 class="text-xl font-bold">APBISDI</h2>
            </div>
            <h2
              class="text-[#0d121b] dark:text-white text-3xl font-bold leading-tight tracking-tight"
            >
              Pendaftaran Akun
            </h2>
            <p class="text-[#0d121b] dark:text-gray-400 text-sm">
              Masukkan data diri Anda untuk membuat akun dan mendapatkan akses
              ke sistem.
            </p>
          </div>
          <!-- Form Section -->
          <form class="space-y-5">
            <!-- Full Name -->
            <div class="flex flex-col gap-2">
              <label
                class="text-[#0d121b] dark:text-gray-200 text-sm font-medium leading-normal"
                >Nama Lengkap (Beserta Gelar)</label
              >
              <div class="relative">
                <input
                  class="form-input flex w-full rounded-lg text-[#0d121b] dark:text-white border border-[#cfd7e7] dark:border-gray-700 bg-white dark:bg-[#1a2131] h-12 placeholder:text-[#4c669a] px-4 text-base font-normal"
                  placeholder="Masukkan Nama Lengkap Anda"
                  type="text"
                />
              </div>
            </div>
            <!-- Email Address -->
            <div class="flex flex-col gap-2">
              <label
                class="text-[#0d121b] dark:text-gray-200 text-sm font-medium leading-normal"
              >
                Email</label
              >
              <div class="relative">
                <input
                  class="form-input flex w-full rounded-lg text-[#0d121b] dark:text-white border border-[#cfd7e7] dark:border-gray-700 bg-white dark:bg-[#1a2131] h-12 placeholder:text-[#4c669a] px-4 text-base font-normal"
                  placeholder="name@gmail.com"
                  type="email"
                />
              </div>
            </div>
            <div class="flex flex-col gap-2">
              <label
                class="text-[#0d121b] dark:text-gray-200 text-sm font-medium"
              >
                Password
              </label>

              <div class="relative">
                <input
                  :type="showPassword ? 'text' : 'password'"
                  placeholder="Min. 8 characters"
                  class="form-input flex w-full rounded-lg text-[#0d121b] dark:text-white border border-[#cfd7e7] dark:border-gray-700 bg-white dark:bg-[#1a2131] h-12 px-4 pr-12 placeholder:text-[#4c669a] text-base font-normal focus:outline-none focus:ring-2 focus:ring-primary"
                />

                <button
                  type="button"
                  @click="togglePassword"
                  class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 z-10"
                >
                  <span class="material-symbols-outlined">
                    {{ showPassword ? "visibility" : "visibility_off" }}
                  </span>
                </button>
              </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="flex flex-col gap-2">
                <label
                  class="text-[#0d121b] dark:text-gray-200 text-sm font-medium"
                >
                  Tipe Akun
                </label>

                <select
                  v-model="tipeAkun"
                  class="form-input w-full rounded-lg h-12 px-4 border border-[#cfd7e7] dark:border-gray-700 bg-white dark:bg-[#1a2131] text-[#0d121b] dark:text-white"
                >
                  <option disabled value="">Pilih Tipe</option>
                  <option value="selectInstansi">Institusi</option>
                  <option value="selectIndividu">Individu</option>
                </select>
              </div>
              <div id="formInstansi" class="hidden flex-col gap-2"></div>
              <div
                v-if="tipeAkun === 'selectIndividu'"
                ref="dropdownRef"
                class="flex flex-col gap-2 relative"
              >
                <label
                  class="text-[#0d121b] dark:text-gray-200 text-sm font-medium"
                >
                  Cari Institusi
                </label>

                <input
                  v-model="institusiInput"
                  @focus="showDropdown = true"
                  type="text"
                  placeholder="Ketik nama institusi..."
                  class="w-full h-12 rounded-lg px-4 border border-[#cfd7e7] dark:border-gray-700 bg-white dark:bg-[#1a2131] text-[#0d121b] dark:text-white focus:ring-2 focus:ring-primary focus:outline-none"
                />

                <ul
                  v-if="showDropdown && filteredInstitusi.length"
                  class="absolute top-full mt-1 w-full max-h-48 overflow-y-auto bg-white dark:bg-[#1a2131] border border-slate-200 dark:border-slate-700 rounded-lg shadow-lg z-20"
                >
                  <li
                    v-for="item in filteredInstitusi"
                    :key="item"
                    @click="selectInstitusi(item)"
                    class="px-4 py-2 cursor-pointer hover:bg-blue-100 dark:hover:bg-gray-700"
                  >
                    {{ item }}
                  </li>
                </ul>

                <div
                  v-if="showNotFoundMessage"
                  class="absolute top-full mt-1 w-full bg-white dark:bg-[#1a2131] border border-red-200 dark:border-red-500/30 rounded-lg shadow-lg z-20 px-4 py-3 text-sm text-red-600 dark:text-red-400"
                >
                  <p class="font-medium">Institusi belum terdaftar</p>
                  <p class="text-xs mt-1">
                    Silakan daftarkan institusi Anda terlebih dahulu.
                  </p>
                </div>
              </div>
            </div>

            <button
              class="w-full bg-blue-700 hover:bg-blue-400 text-white font-bold py-3.5 rounded-lg transition-colors shadow-lg shadow-primary/20 flex items-center justify-center gap-2"
            >
              <span>Register Account</span>
              <span class="material-symbols-outlined text-lg"
                >arrow_forward</span
              >
            </button>
          </form>
          <div
            class="pt-6 border-t border-[#e7ebf3] dark:border-gray-800 flex flex-col items-center gap-6"
          >
            <RouterLink
              class="text-[#4c669a] dark:text-gray-400 text-sm hover:text-blue-500 transition-colors flex items-center gap-1"
              to="/"
            >
              <span class="material-symbols-outlined text-base"
                >arrow_back</span
              >
              Back to homepage
            </RouterLink>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";
import Logo from "../assets/logoapbisdi2.png";

const tipeAkun = ref("");
const institusiInput = ref("");
const showDropdown = ref(false);

const dropdownRef = ref(null);

const institusiList = ref([
  "Universitas A",
  "Universitas B",
  "Politeknik C",
  "Institut D",
]);

const filteredInstitusi = computed(() => {
  return institusiList.value.filter((item) =>
    item.toLowerCase().includes(institusiInput.value.toLowerCase()),
  );
});

const selectInstitusi = (nama) => {
  institusiInput.value = nama;
  showDropdown.value = false;
};

const handleClickOutside = (event) => {
  if (dropdownRef.value && !dropdownRef.value.contains(event.target)) {
    showDropdown.value = false;
  }
};

onMounted(() => {
  document.addEventListener("click", handleClickOutside);
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleClickOutside);
});

const showNotFoundMessage = computed(() => {
  return (
    showDropdown.value &&
    institusiInput.value.length > 0 &&
    filteredInstitusi.value.length === 0
  );
});

const showPassword = ref(false);

const togglePassword = () => {
  showPassword.value = !showPassword.value;
};
</script>
