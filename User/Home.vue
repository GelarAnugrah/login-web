<template>
  <section class="mx-auto w-full px-6 lg:px-10 py-8">
    <div class="mx-auto w-full px-6 lg:px-10 py-8">
      <div class="overflow-hidden rounded-xl bg-slate-200 dark:bg-slate-800">
        <div
          class="flex min-h-140 flex-col gap-6 bg-cover bg-center bg-no-repeat items-start justify-center px-8 lg:px-20 relative"
          data-alt="Professional office setting with educators collaborating"
          style="
            background-image:
              linear-gradient(rgba(0, 0, 0, 0.6) 0%, rgba(0, 0, 0, 0.7) 100%),
              url(&quot;https://lh3.googleusercontent.com/aida-public/AB6AXuAydKVwK7GAcXvP4g6-M-GoQV7CuqIdRGWL_yaLQfzynyp7SprF8vZdlqvjh9eRIM9PmnPRnPKbvB7tpZmlIhHiGcC0pkOpWevYSIiDy6cXaylr_SsGwngtcAHcZLXD1qio7yUdG8C5usor11bBEIDh8SeHGzUcuzbIZlu1NRAaQpb9TQLa2-LagTS6UgPO94nYNrm4S-ihJSTq5kjvUUC33LSj4fV0OejjY0Y2djQsv9fnHfHSLCzQQF7337cu6cx58ZT3J5BBBKY&quot;);
          "
        >
          <div class="flex flex-col gap-4 max-w-175">
            <h1 class="text-white text-4xl font-black leading-tight tracking-tight lg:text-6xl">Bersama APBISDI, Membangun Standar dan Masa Depan Bisnis Digital Indonesia</h1>
            <p class="text-white/90 text-lg font-medium leading-relaxed">Wadah kolaborasi akademisi dan praktisi bisnis digital Indonesia untuk penguatan pendidikan dan ekosistem digital nasional.</p>
          </div>
          <div class="flex flex-wrap gap-4 mt-4">
            <RouterLink to="/register" class="flex min-w-40 cursor-pointer items-center justify-center rounded-lg h-12 px-6 bg-blue-600 text-white text-base font-bold transition-all hover:scale-105"> Daftar Sekarang </RouterLink>
            <button class="flex min-w-40 cursor-pointer items-center justify-center rounded-lg h-12 px-6 bg-white/10 text-white border border-white/30 backdrop-blur-sm text-base font-bold transition-all hover:bg-white/20">
              Tentang Kami
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
  <section class="mx-auto max-w-7xl px-6 lg:px-10 pb-12">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <div class="flex flex-col gap-2 rounded-xl p-8 border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-sm">
        <span class="material-symbols-outlined text-primary text-3xl mb-2">groups</span>
        <p class="text-slate-500 dark:text-slate-400 text-sm font-medium uppercase tracking-wider">Members Active</p>
        <p class="text-3xl font-black">1,200+</p>
      </div>
      <div class="flex flex-col gap-2 rounded-xl p-8 border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-sm">
        <span class="material-symbols-outlined text-primary text-3xl mb-2">map</span>
        <p class="text-slate-500 dark:text-slate-400 text-sm font-medium uppercase tracking-wider">Provinces Covered</p>
        <p class="text-3xl font-black">38</p>
      </div>
      <div class="flex flex-col gap-2 rounded-xl p-8 border border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900 shadow-sm">
        <span class="material-symbols-outlined text-primary text-3xl mb-2">workspace_premium</span>
        <p class="text-slate-500 dark:text-slate-400 text-sm font-medium uppercase tracking-wider">Years Active</p>
        <p class="text-3xl font-black">15+</p>
      </div>
    </div>
  </section>
  <section class="bg-white dark:bg-background-dark py-20">
    <div class="mx-auto max-w-7xl px-6 lg:px-10">
      <div class="flex flex-col gap-12">
        <div class="flex flex-col gap-4 text-center items-center">
          <h2 class="text-3xl font-black tracking-tight lg:text-4xl max-w-180">Program Unggulan Kami</h2>
          <p class="text-slate-600 dark:text-slate-400 text-lg max-w-180">
            Inisiatif strategis APBISDI dirancang untuk mendukung pengembangan profesi, peningkatan standar kompetensi, penguatan kurikulum, serta kolaborasi akademisi dan praktisi dalam ekosistem bisnis digital Indonesia.
          </p>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <!-- Feature 1 -->
          <div class="flex flex-col gap-4 rounded-xl border border-slate-200 dark:border-slate-800 bg-background-light dark:bg-slate-900/50 p-6 hover:border-primary/50 transition-colors group">
            <div class="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-white transition-all">
              <span class="material-symbols-outlined">verified</span>
            </div>
            <div class="flex flex-col gap-2">
              <h3 class="text-lg font-bold">Sertifikasi</h3>
              <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed">Standardisasi kompetensi profesional melalui program sertifikasi kepemimpinan BK yang diakui secara nasional.</p>
            </div>
          </div>
          <div class="flex flex-col gap-4 rounded-xl border border-slate-200 dark:border-slate-800 bg-background-light dark:bg-slate-900/50 p-6 hover:border-primary/50 transition-colors group">
            <div class="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-white transition-all">
              <span class="material-symbols-outlined">diversity_3</span>
            </div>
            <div class="flex flex-col gap-2">
              <h3 class="text-lg font-bold">Workshop</h3>
              <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed">Pelatihan intensif berkala untuk meningkatkan kapabilitas manajerial dan teknis bagi para pimpinan BK.</p>
            </div>
          </div>
          <div class="flex flex-col gap-4 rounded-xl border border-slate-200 dark:border-slate-800 bg-background-light dark:bg-slate-900/50 p-6 hover:border-primary/50 transition-colors group">
            <div class="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-white transition-all">
              <span class="material-symbols-outlined">gavel</span>
            </div>
            <div class="flex flex-col gap-2">
              <h3 class="text-lg font-bold">Advokasi</h3>
              <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed">Pendampingan dan pemberian masukan strategis kepada pemerintah terkait kebijakan pendidikan BK.</p>
            </div>
          </div>
          <div class="flex flex-col gap-4 rounded-xl border border-slate-200 dark:border-slate-800 bg-background-light dark:bg-slate-900/50 p-6 hover:border-primary/50 transition-colors group">
            <div class="w-12 h-12 rounded-lg bg-primary/10 flex items-center justify-center text-primary group-hover:bg-primary group-hover:text-white transition-all">
              <span class="material-symbols-outlined">search_insights</span>
            </div>
            <div class="flex flex-col gap-2">
              <h3 class="text-lg font-bold">Riset</h3>
              <p class="text-slate-600 dark:text-slate-400 text-sm leading-relaxed">Mendorong pengembangan ilmu bimbingan dan konseling berbasis data melalui penelitian kolaboratif.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
  <section class="mx-auto max-w-7xl px-6 lg:px-10 py-20">
    <div class="flex items-center justify-between mb-10">
      <h2 class="text-2xl lg:text-3xl font-bold tracking-tight">Berita &amp; Informasi Terbaru</h2>
      <a class="text-primary font-bold text-sm flex items-center gap-2 hover:underline" href="#"> Lihat Semua <span class="material-symbols-outlined text-sm">arrow_forward</span> </a>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <div class="flex flex-col gap-4 group cursor-pointer">
        <div class="overflow-hidden rounded-xl aspect-16/10 bg-slate-200 dark:bg-slate-800">
          <img
            class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            data-alt="Modern conference room with presentation screen"
            src="https://lh3.googleusercontent.com/aida-public/AB6AXuBXwuqQ4NusnKEgpGoBFY2lYvq5giaRvSPtZelAcUJpOVurVtLHb1la4bJJPQ4ccW2RAmDUMm0kDDXxDbcd9B9zmVxX6XKqs2yakuUm41PkO25qeqKtbEtgeXtgDM7Uhc9cJA9QUz8wq5Ea9h2eQJabO-RVAejKJdOB2mGBmT40wEYf2WI1dHkVxd4yS_O6tr4-8BgP1xTiH63n_nWPnuKsoCwngOUuuYvE_ZFiMehUruqSrwQ4anOzYZ-0Rr6sVA9nsRsQcGEz8gI"
          />
        </div>
        <div class="flex flex-col gap-2">
          <span class="text-primary text-xs font-bold uppercase tracking-widest">Konferensi</span>
          <h3 class="text-xl font-bold leading-tight group-hover:text-primary transition-colors">Rapat Kerja Nasional 2024: Memperkuat Peran BK di Era Digital</h3>
          <p class="text-slate-500 text-sm line-clamp-2">Pertemuan tahunan yang dihadiri oleh pimpinan BK dari 38 provinsi untuk membahas kurikulum masa depan.</p>
        </div>
      </div>
      <div class="flex flex-col gap-4 group cursor-pointer">
        <div class="overflow-hidden rounded-xl aspect-16/10 bg-slate-200 dark:bg-slate-800">
          <img
            class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            data-alt="Group of educators discussing around a laptop"
            src="https://lh3.googleusercontent.com/aida-public/AB6AXuCmPfDjf-9cgla-C1OwRTkD6WAq9hZzASdynBqg1EduaxpNSkJdAJ_ihUWtM-oW6Qh22lZNYeMMRtLbZcKGKCDYIktVK0-avl7Uxtc0KzvKwjXhqvx8QfmRfN3LEESs8WGCOZbZo9u1WBJe_qAymv4dop10InNF98nEk1M8nLdIZZg-Pjii1GMmFJYXeEEN1w_PXmyuyvt7SDfX1Cqu5ihOPUVQ45TqkhmEX54C62C8i3HN5VF8shA8jiJGOSfYIy0ssfOaZli1QyE"
          />
        </div>
        <div class="flex flex-col gap-2">
          <span class="text-primary text-xs font-bold uppercase tracking-widest">Kolaborasi</span>
          <h3 class="text-xl font-bold leading-tight group-hover:text-primary transition-colors">Kerjasama APBISDI dan Kemdikbud untuk Penguatan Karakter</h3>
          <p class="text-slate-500 text-sm line-clamp-2">Inisiatif baru dalam pengembangan modul penguatan profil pelajar pancasila melalui pendekatan BK.</p>
        </div>
      </div>
      <div class="flex flex-col gap-4 group cursor-pointer">
        <div class="overflow-hidden rounded-xl aspect-16/10 bg-slate-200 dark:bg-slate-800">
          <img
            class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
            data-alt="Academic certificate and fountain pen on desk"
            src="https://lh3.googleusercontent.com/aida-public/AB6AXuB0gL0Wjr5TfE6P2W6gRTtQCDVzfNE7wNLIpBX03XzEBc_WsmYlC2NFQ9hqLjeIUIzjXOh8-Cc2nCxoxX7OTj0uG0e_WLDUPlZ4oaVoyVq2_HO5uuA5PYWXIYe2N3_pkbVQEhDKxZN2klaXvZDKiqNph19gjyRUsgV0kEBMeGq9HmHxKpvrYN-WOrtGMARRb7ISzshn-QDYw98XLpD6ckuVvMgTdKJ1EmPPfZvvyT0Qu6rUon22AJtL9FL603eAlQspSdsS2VQQOF0"
          />
        </div>
        <div class="flex flex-col gap-2">
          <span class="text-primary text-xs font-bold uppercase tracking-widest">Sertifikasi</span>
          <h3 class="text-xl font-bold leading-tight group-hover:text-primary transition-colors">Pembukaan Pendaftaran Sertifikasi Kepemimpinan Gelombang III</h3>
          <p class="text-slate-500 text-sm line-clamp-2">Segera daftarkan diri Anda untuk mengikuti program peningkatan kompetensi pimpinan BK tahun ini.</p>
        </div>
      </div>
    </div>
  </section>
  <section class="bg-slate-50 dark:bg-slate-900/30 py-16">
    <div class="mx-auto max-w-7xl px-6 lg:px-10">
      <p class="text-center text-slate-500 dark:text-slate-400 text-sm font-bold uppercase tracking-[0.2em] mb-10">Institutional Partners</p>
      <div class="flex flex-wrap items-center justify-center gap-12 md:gap-20 opacity-50 grayscale hover:grayscale-0 transition-all duration-500">
        <div class="flex items-center gap-2 font-bold text-2xl text-slate-800 dark:text-slate-200"><span class="material-symbols-outlined">school</span> UNESA</div>
        <div class="flex items-center gap-2 font-bold text-2xl text-slate-800 dark:text-slate-200"><span class="material-symbols-outlined">account_balance</span> KEMDIKBUD</div>
        <div class="flex items-center gap-2 font-bold text-2xl text-slate-800 dark:text-slate-200"><span class="material-symbols-outlined">local_library</span> UPI</div>
        <div class="flex items-center gap-2 font-bold text-2xl text-slate-800 dark:text-slate-200"><span class="material-symbols-outlined">history_edu</span> ABKIN</div>
        <div class="flex items-center gap-2 font-bold text-2xl text-slate-800 dark:text-slate-200"><span class="material-symbols-outlined">auto_stories</span> UNY</div>
      </div>
    </div>
  </section>
</template>
