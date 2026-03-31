<script setup>
import { Menu, User, ArrowRight, Instagram, Twitter, X } from '@lucide/vue';

const isMenuOpen = ref(false);
</script>

<template>
  <div class="min-h-screen flex flex-col antialiased text-black" style="font-family: 'Plus Jakarta Sans', sans-serif;">
    
    <header class="bg-white sticky top-0 z-50">
      <nav class="px-12 h-[80px] flex items-center justify-between">
        
        <button @click="isMenuOpen = true" class="flex items-center gap-[14px]">
          <Menu class="w-[22px] h-[22px]" />
          <span class="text-[14px] font-regular">Menu</span>
        </button>

        <NuxtLink to="#" class="h-[30px] flex items-center justify-center text-black" href="#">
          <img src="/asset/img/logo/logo_gsmn.svg" alt="Logo gsmn." class="h-full w-auto" />
        </NuxtLink>

        <button class="flex items-center gap-[14px]">
          <User class="w-[22px] h-[22px]" />
          <span class="text-[14px] font-regular">Masuk</span>
        </button>

      </nav>
    </header>

    <main class="flex h-[calc(100vh-80px)] w-full">
      
      <NuxtLink to="/b2b" class="relative w-1/2 h-full group overflow-hidden block cursor-pointer">
        <img src="https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?q=80&w=1920" alt="B2B" class="absolute inset-0 w-full h-full object-cover z-0" />
        
        <video autoplay loop muted class="absolute inset-0 w-full h-full object-cover z-0 opacity-0 group-hover:opacity-100 transition-opacity duration-700">
          <source src="https://assets.mixkit.co/videos/download/mixkit-working-late-at-the-office-and-drinking-coffee-4247-medium.mp4" type="video/mp4" />
        </video>
        
        <div class="absolute inset-0 bg-black/25 group-hover:bg-black/30 transition-colors z-10"></div>

        <div class="absolute left-12 right-12 bottom-[50px] z-20 flex justify-between items-end">
          
          <div class="relative">
            <div class="absolute bottom-0 left-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500 w-[500px] pointer-events-none">
              <p class="text-[24px] font-semibold text-white drop-shadow-sm leading-snug">Solusi Perangkat Lunak & Sistem Kasir Cerdas</p>
            </div>

            <div class="relative z-10 transition-transform duration-500 origin-bottom-left group-hover:-translate-y-[80px] group-hover:scale-[0.5] text-white">
              <img src="/asset/img/logo/logo_gsmn-studio-white.svg" alt="gsmn studio." class="h-[70px] w-auto" />
            </div>
          </div>

          <div class="relative w-8 h-8 overflow-hidden flex items-center justify-center text-white mb-2">
            <ArrowRight class="absolute w-8 h-8 transition-transform duration-500 group-hover:translate-x-[150%]" />
            <ArrowRight class="absolute w-8 h-8 -translate-x-[150%] transition-transform duration-500 group-hover:translate-x-0" />
          </div>

        </div>
      </NuxtLink>


      <NuxtLink to="/invitation" class="relative w-1/2 h-full group overflow-hidden block cursor-pointer">
        <img src="https://images.unsplash.com/photo-1532712938310-34cb3982ef74?q=80&w=1920" alt="Invitation" class="absolute inset-0 w-full h-full object-cover z-0" />
        
        <video autoplay loop muted class="absolute inset-0 w-full h-full object-cover z-0 opacity-0 group-hover:opacity-100 transition-opacity duration-700">
          <source src="https://assets.mixkit.co/videos/download/mixkit-hands-of-a-person-unwrapping-a-wedding-invitation-4330-medium.mp4" type="video/mp4" />
        </video>
        
        <div class="absolute inset-0 bg-black/25 z-10 group-hover:bg-black/30 transition-colors duration-500"></div>

        <div class="absolute left-12 right-12 bottom-[50px] z-20 flex justify-between items-end">
          
          <div class="relative">
            <div class="absolute bottom-0 left-0 opacity-0 group-hover:opacity-100 transition-opacity duration-500 w-[500px] pointer-events-none">
              <p class="text-[24px] font-semibold text-white drop-shadow-sm leading-snug">Undangan Digital Eksklusif untuk Perayaan Apapun</p>
            </div>

            <div class="relative z-10 transition-transform duration-500 origin-bottom-left group-hover:-translate-y-[80px] group-hover:scale-[0.5] text-white">
              <img src="/asset/img/logo/logo_gsmn-signature-white.svg" alt="gsmn signature" class="h-[70px] w-auto" />
            </div>
          </div>

          <div class="relative w-8 h-8 overflow-hidden flex items-center justify-center text-white mb-2">
            <ArrowRight class="absolute w-8 h-8 transition-transform duration-500 group-hover:translate-x-[150%]" />
            <ArrowRight class="absolute w-8 h-8 -translate-x-[150%] transition-transform duration-500 group-hover:translate-x-0" />
          </div>

        </div>
      </NuxtLink>

    </main>

    <footer class="bg-white pt-12 pb-12 px-12">
      
      <div class="flex flex-wrap gap-[160px] mb-[64px]">
        
        <div>
          <h4 class="text-[14px] font-semibold uppercase tracking-[0.05em] mb-[32px] text-black">Layanan</h4>
          <ul class="space-y-[16px] text-[14px] text-neutral-600">
            <li><NuxtLink to="/b2b" class="hover:text-black transition-colors">gsmn studio</NuxtLink></li>
            <li><NuxtLink to="/invitation" class="hover:text-black transition-colors">gsmn signature</NuxtLink></li>
          </ul>
        </div>

        <div>
          <h4 class="text-[14px] font-semibold uppercase tracking-[0.05em] mb-[32px] text-black">Hukum</h4>
          <ul class="space-y-[16px] text-[14px] text-neutral-600">
            <li><a href="#" class="hover:text-black transition-colors">Kebijakan Privasi</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Syarat dan Ketentuan</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Kuki</a></li>
          </ul>
        </div>

        <div>
          <h4 class="text-[14px] font-semibold uppercase tracking-[0.05em] mb-[32px] text-black">Tentang Kami</h4>
          <ul class="space-y-[16px] text-[14px] text-neutral-600">
            <li><a href="#" class="hover:text-black transition-colors">Tentang gsmn</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Artikel terkait</a></li>
            <li><a href="#" class="hover:text-black transition-colors">Kontak</a></li>
          </ul>
        </div>

      </div>

      <div class="border-t border-[#DDDDDD] pt-[32px] flex justify-between items-center">
        <p class="text-[14px] text-neutral-600">&copy; 2026 Gusman. All Rights Reserved.</p>
        
        <div class="flex items-center gap-[24px]">
          <a href="#" target="_blank" class="text-neutral-600 hover:text-black transition-colors">
            <Instagram class="w-[20px] h-[20px]" />
          </a>
          <a href="#" target="_blank" class="text-neutral-600 hover:text-black transition-colors">
            <Twitter class="w-[20px] h-[20px]" />
          </a>
        </div>
      </div>

    </footer>

  </div>
</template>

<style>
/* Impor Google Font Plus Jakarta Sans */
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,200..800;1,200..800&display=swap');
</style>