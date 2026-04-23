<template>
  <div
    class="mesh-gradient font-body-md text-on-background min-h-screen relative flex flex-col items-center justify-center"
  >
    <main class="w-full flex flex-col items-center justify-center p-6 gap-xl z-10">
      
      <!-- Logo -->
      <div class="flex flex-col items-center gap-2 mb-2">
        <div
      
        >
          <img src="/apbisdi2.png">

        </div>
      </div>

      <!-- Card -->
      <section
        class="w-full bg-white/70 backdrop-blur-xl rounded-3xl shadow-[0_20px_50px_rgba(0,0,0,0.2)] border border-white/40 max-w-[500px] p-10 md:p-12"
      >
        <div class="mb-8 text-center">
          <h2 class="text-4xl font-bold text-gray-800 mb-2">
            Keanggotaan APBISDI
          </h2>
          <p class="text-gray-800">
            Silakan masuk ke akun anda untuk mengakses layanan dan fitur yang tersedia
          </p>
        </div>

        <form @submit.prevent="login" class="space-y-6">
          
          <!-- Email -->
          <div class="space-y-2">
            <label for="email" class="block text-sm font-medium text-gray-800">
              Email
            </label>
            <input
              v-model="email"
              id="email"
              type="email"
              class="w-full py-3 px-4 border border-gray-800 rounded-xl bg-white/50 focus:ring-2 focus:ring-blue-500 outline-none"
              placeholder="Masukkan email"
            />
          </div>

          <!-- Password -->
          <div class="space-y-2">
            <div class="flex justify-between items-center">
              <label
                for="password"
                class="text-sm font-medium text-gray-800"
              >
                Password
              </label>
              <a href="#" class="text-sm text-blue-800 hover:underline">
                Lupa password?
              </a>
            </div>

            <div class="relative">
              <input
                v-model="password"
                :type="showPassword ? 'text' : 'password'"
                id="password"
                class="w-full py-3 px-4 border border-gray-800 rounded-xl bg-white/50 focus:ring-2 focus:ring-blue-500 outline-none"
                placeholder="Masukkan password"
              />

              <button
                type="button"
                @click="showPassword = !showPassword"
                class="absolute right-4 top-1/2 -translate-y-1/2 text-gray-500"
              >
                <span class="material-symbols-outlined text-[20px]">
                  {{ showPassword ? "visibility_off" : "visibility" }}
                </span>
              </button>
            </div>
          </div>

          <!-- Button -->
          <button
            type="submit"
            class="w-full bg-blue-600 text-white font-semibold py-4 rounded-xl shadow-lg hover:bg-blue-700 transition"
          >
            Login
          </button>

          <!-- Register -->
          <div class="text-center pt-2">
            <p class="text-sm text-gray-800">
              Belum mempunyai akun?
              <a href="#" class="text-blue-600 font-bold hover:underline ml-1">
                Registrasi
              </a>
            </p>
          </div>
        </form>
      </section>
    </main>
  </div>
</template>

<script setup>
import { ref } from "vue";

const email = ref("");
const password = ref("");
const showPassword = ref(false);

const login = () => {
  alert(`Login dengan email: ${email.value}`);
};
</script>

<style>
@import url("https://fonts.googleapis.com/css2?family=Manrope:wght@400;700&family=Inter:wght@400;500;600&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined");

body {
  margin: 0;
  font-family: "Inter", sans-serif;
}

.mesh-gradient {
  background-image: url('https://images.unsplash.com/photo-1486406146926-c627a92ad1ab');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
</style>
