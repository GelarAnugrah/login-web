
<template class="bg-background-light dark:bg-background-dark text-[#111418] dark:text-white min-h-screen">
<div class="flex min-h-screen">
<!-- Main Content Area -->
<main class="flex-1">

<div class="p-3 max-w-7xl mx-auto">
<!-- Page Heading -->
<div class="mb-8">
<h2 class="text-[#111418] dark:text-white text-3xl font-black leading-tight tracking-tight">Pengaturan Profil</h2>
<p class="text-[#617589] dark:text-gray-400 text-base mt-1">Kelola informasi profil dan keamanan akun Anda di sini.</p>
</div>
<div class="grid grid-cols-1 gap-8">
<!-- Section 1: Informasi Profil -->
<section class="bg-white dark:bg-[#1a2632] rounded-xl border border-[#f0f2f4] dark:border-gray-800 overflow-hidden shadow-sm">
<div class="px-6 py-4 border-b border-[#f0f2f4] dark:border-gray-800">
<h3 class="text-lg font-bold text-[#111418] dark:text-white">Informasi Profil</h3>
</div>
<div class="p-6">
<div class="grid grid-cols-1 md:grid-cols-2 gap-6">
<div class="flex flex-col gap-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300">Nama Lengkap</label>
<div class="flex items-center px-4 py-3 bg-background-light dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-800 rounded-lg text-[#617589] dark:text-gray-400 cursor-not-allowed">
<span class="material-symbols-outlined text-sm mr-2">person</span>
                                        Budi Santoso, M.Kom.
                                    </div>
</div>
<div class="flex flex-col gap-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300">Alamat Email</label>
<div class="flex items-center px-4 py-3 bg-background-light dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-800 rounded-lg text-[#617589] dark:text-gray-400 cursor-not-allowed">
<span class="material-symbols-outlined text-sm mr-2">mail</span>
                                        budi.santoso@institusi.ac.id
                                    </div>
</div>
<div class="flex flex-col gap-2 md:col-span-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300">Institusi / Universitas</label>
<div class="flex items-center px-4 py-3 bg-background-light dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-800 rounded-lg text-[#617589] dark:text-gray-400 cursor-not-allowed">
<span class="material-symbols-outlined text-sm mr-2">account_balance</span>
                                        Universitas Teknologi APBISDI Indonesia
                                    </div>
</div>
</div>
<div class="mt-4 flex items-start gap-2 text-xs text-[#617589] dark:text-gray-500">
<span class="material-symbols-outlined text-sm">info</span>
<p>Informasi institusi dan nama disesuaikan dengan data keanggotaan resmi. Hubungi admin untuk perubahan data dasar.</p>
</div>
</div>
</section>
<!-- Section 2: Keamanan & Kata Sandi -->
<section class="bg-white dark:bg-[#1a2632] rounded-xl border border-[#f0f2f4] dark:border-gray-800 overflow-hidden shadow-sm">
<div class="px-6 py-4 border-b border-[#f0f2f4] dark:border-gray-800">
<h3 class="text-lg font-bold text-[#111418] dark:text-white">Keamanan &amp; Kata Sandi</h3>
</div>
<div class="p-6">
<form
  id="changePasswordForm"
  ref="formRef"
  @submit.prevent="handleSubmit"
  class="flex flex-col gap-6 max-w-6xl"
>

<!-- Current Password -->
<div class="flex flex-col gap-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300" for="current-password">Kata Sandi Saat Ini</label>
<div class="relative">
<input class="w-full px-4 py-3 bg-white dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-700 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition-all outline-none text-[#111418] dark:text-white" id="current-password"    ref="currentPassword" placeholder="Masukkan kata sandi lama" type="password"/>
<button
  type="button"
  @click="togglePassword($event)"
  class="absolute right-3 top-1/2 -translate-y-1/2 text-[#617589] hover:text-primary"
>
  <span class="material-symbols-outlined">visibility_off</span>
</button>
</div>
</div>
<!-- New Password -->
<div class="flex flex-col gap-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300" for="new-password">Kata Sandi Baru</label>
<div class="relative">
<input class="w-full px-4 py-3 bg-white dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-700 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition-all outline-none text-[#111418] dark:text-white" id="new-password"   ref="newPassword" placeholder="Min. 8 karakter" type="password"/>
<button
  type="button"
  @click="togglePassword($event)"
  class="absolute right-3 top-1/2 -translate-y-1/2 text-[#617589] hover:text-primary"
>
  <span class="material-symbols-outlined">visibility_off</span>
</button>
</div>
<div class="grid grid-cols-4 gap-1 mt-1">
<div class="h-1 bg-gray-200 dark:bg-gray-700 rounded-full"></div>
<div class="h-1 bg-gray-200 dark:bg-gray-700 rounded-full"></div>
<div class="h-1 bg-gray-200 dark:bg-gray-700 rounded-full"></div>
<div class="h-1 bg-gray-200 dark:bg-gray-700 rounded-full"></div>
</div>
<p class="text-[10px] text-[#617589] dark:text-gray-500">Gunakan kombinasi huruf besar, kecil, angka, dan simbol.</p>
</div>
<!-- Confirm New Password -->
<div class="flex flex-col gap-2">
<label class="text-sm font-bold text-[#111418] dark:text-gray-300" for="confirm-password">Konfirmasi Kata Sandi Baru</label>
<div class="relative">
<input class="w-full px-4 py-3 bg-white dark:bg-background-dark border border-[#f0f2f4] dark:border-gray-700 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent transition-all outline-none text-[#111418] dark:text-white" id="confirm-password"  ref="confirmPassword" placeholder="Ulangi kata sandi baru" type="password"/>
<button
  type="button"
  @click="togglePassword($event)"
  class="absolute right-3 top-1/2 -translate-y-1/2 text-[#617589] hover:text-primary"
>
  <span class="material-symbols-outlined">visibility_off</span>
</button>

</div>
</div>
<div class="pt-4 flex items-center justify-between">
<button class="bg-blue-600 hover:bg-blue-300 text-semibold px-8 py-3 rounded-lg font-bold text-sm tracking-wide shadow-lg shadow-primary/20 transition-all flex items-center gap-2" type="submit">
<span class="material-symbols-outlined text-sm">save</span>
                                        Perbarui Kata Sandi
                                    </button>
<button
  type="button"
  @click="handleReset"
  class="text-semibold bg-red-500 px-8 py-3 rounded-lg hover:bg-red-300 font-medium text-sm transition-colors">
                                        Batalkan
                                    </button>
</div>
</form>
</div>
</section>
</div>
</div>
</main>
</div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const formRef = ref(null);
const currentPassword = ref(null);
const newPassword = ref(null);
const confirmPassword = ref(null);
const strengthBars = ref([]);

onMounted(() => {
  if (!formRef.value) return;

  /* ========= TOGGLE MATA ========= */
  const toggleButtons =
    formRef.value.querySelectorAll("button[type='button']");

  toggleButtons.forEach((btn) => {
    btn.addEventListener("click", () => {
      const input = btn.closest(".relative")?.querySelector("input");
      const icon = btn.querySelector("span");

      if (!input || !icon) return;

      const hidden = input.type === "password";
      input.type = hidden ? "text" : "password";
      icon.textContent = hidden ? "visibility" : "visibility_off";
    });
  });

  /* ========= PASSWORD STRENGTH ========= */
  strengthBars.value =
    formRef.value.querySelectorAll(".grid.grid-cols-4 > div");

  newPassword.value.addEventListener("input", () => {
    const val = newPassword.value.value;
    let strength = 0;

    if (val.length >= 8) strength++;
    if (/[A-Z]/.test(val)) strength++;
    if (/[0-9]/.test(val)) strength++;
    if (/[a-z]/.test(val)) strength++;
    if (/[^A-Za-z0-9]/.test(val)) strength++;

    strengthBars.value.forEach((bar, i) => {
      bar.className =
        "h-1 rounded-full " +
        (i < strength
          ? strength <= 2
            ? "bg-yellow-400"
            : "bg-green-500"
          : "bg-gray-200 dark:bg-gray-700");
    });
  });
});

/* ========= SUBMIT ========= */
const handleSubmit = () => {
  if (
    !currentPassword.value.value ||
    !newPassword.value.value ||
    !confirmPassword.value.value
  ) {
    alert("Semua field harus diisi terlebih dahulu");
    return;
  }

  const passwordErrors = validatePasswordRules(
    newPassword.value.value
  );

  if (passwordErrors.length > 0) {
    alert(passwordErrors.join("\n"));
    return;
  }

  if (
    newPassword.value.value !==
    confirmPassword.value.value
  ) {
    alert("Konfirmasi kata sandi tidak sama");
    return;
  }

  const payload = {
    current_password: currentPassword.value.value,
    new_password: newPassword.value.value,
    new_password_confirmation:
      confirmPassword.value.value,
  };

  console.log("Payload siap backend:", payload);
};


const validatePasswordRules = (password) => {
  const errors = [];

  if (!/[a-z]/.test(password)) {
    errors.push("Password harus mengandung huruf kecil (a-z)");
  }

  if (!/[A-Z]/.test(password)) {
    errors.push("Password harus mengandung huruf besar (A-Z)");
  }

  if (!/[0-9]/.test(password)) {
    errors.push("Password harus mengandung angka (0-9)");
  }

  if (!/[^A-Za-z0-9]/.test(password)) {
    errors.push("Password harus mengandung simbol (!@#$%^&*)");
  }

  return errors;
};


/* ========= RESET / BATALKAN ========= */
const handleReset = () => {
  currentPassword.value.value = "";
  newPassword.value.value = "";
  confirmPassword.value.value = "";

  strengthBars.value.forEach((bar) => {
    bar.className = "h-1 bg-gray-200 dark:bg-gray-700 rounded-full";
  });

  const inputs = formRef.value.querySelectorAll("input");
  const icons = formRef.value.querySelectorAll(
    "button[type='button'] span"
  );

  inputs.forEach((i) => (i.type = "password"));
  icons.forEach((i) => (i.textContent = "visibility_off"));
};
</script>


