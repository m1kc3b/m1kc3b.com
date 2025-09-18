<template>
  <div class="page-container">
    <div class="frosted-glass card-container p-8 sm:p-12 rounded-3xl shadow-2xl max-w-lg mx-auto flex flex-col items-center text-center space-y-6">
      <!-- Image et titre -->
      <div class="relative w-24 h-24 sm:w-32 sm:h-32 rounded-full overflow-hidden border-4 border-transparent pulse-border-animation">
        <img src="https://avatars.githubusercontent.com/u/33434520?v=4" alt="Logo de GetLogic" class="w-full h-full object-cover">
      </div>
      <h1 class="text-3xl sm:text-4xl font-extrabold text-white">{{ profile.name }}</h1>
      <p class="font-light text-sm sm:text-base text-gray-400 -mt-2">{{ profile.tagline }}</p>

      <!-- Description -->
      <p class="text-gray-200 mt-4 leading-relaxed">{{ profile.description }}</p>

      <!-- Section des liens (Cal.com et autres) -->
      <div class="w-full space-y-4">
        <!-- Lien vers Cal.com -->
        <a :href="profile.calComUrl" target="_blank" class="group frosted-glass hover:bg-white/10 transition-all duration-300 transform hover:-translate-y-1 block w-full py-3 rounded-xl shadow-lg">
          <div class="flex items-center justify-center space-x-2">
            <!-- <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c5.523 0 10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12 6.477 2 12 2zm0 1.5c-4.694 0-8.5 3.806-8.5 8.5s3.806 8.5 8.5 8.5 8.5-3.806 8.5-8.5-3.806-8.5-8.5-8.5zM12 6a6 6 0 0 0-6 6h1.5a4.5 4.5 0 0 1 4.5-4.5V6zm0 1.5a4.5 4.5 0 0 1 4.5 4.5h-1.5a3 3 0 0 0-3-3V7.5zm0 1.5a3 3 0 0 0-3 3h-1.5a4.5 4.5 0 0 1 4.5-4.5V9z"/></svg> -->
            <span class="text-white font-semibold group-hover:text-white">Book a call</span>
          </div>
        </a>

         <!-- Lien vers Linkedin -->
        <a :href="profile.linkedinUrl" target="_blank" class="group frosted-glass hover:bg-white/10 transition-all duration-300 transform hover:-translate-y-1 block w-full py-3 rounded-xl shadow-lg">
          <div class="flex items-center justify-center space-x-2">
            <!-- <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c5.523 0 10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12 6.477 2 12 2zm0 1.5c-4.694 0-8.5 3.806-8.5 8.5s3.806 8.5 8.5 8.5 8.5-3.806 8.5-8.5-3.806-8.5-8.5-8.5zM12 6a6 6 0 0 0-6 6h1.5a4.5 4.5 0 0 1 4.5-4.5V6zm0 1.5a4.5 4.5 0 0 1 4.5 4.5h-1.5a3 3 0 0 0-3-3V7.5zm0 1.5a3 3 0 0 0-3 3h-1.5a4.5 4.5 0 0 1 4.5-4.5V9z"/></svg> -->
            <span class="text-white font-semibold group-hover:text-white">LinkedIn</span>
          </div>
        </a>

        <!-- Lien vers Github -->
        <a :href="profile.githubUrl" target="_blank" class="group frosted-glass hover:bg-white/10 transition-all duration-300 transform hover:-translate-y-1 block w-full py-3 rounded-xl shadow-lg">
          <div class="flex items-center justify-center space-x-2">
            <!-- <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2c5.523 0 10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12 6.477 2 12 2zm0 1.5c-4.694 0-8.5 3.806-8.5 8.5s3.806 8.5 8.5 8.5 8.5-3.806 8.5-8.5-3.806-8.5-8.5-8.5zM12 6a6 6 0 0 0-6 6h1.5a4.5 4.5 0 0 1 4.5-4.5V6zm0 1.5a4.5 4.5 0 0 1 4.5 4.5h-1.5a3 3 0 0 0-3-3V7.5zm0 1.5a3 3 0 0 0-3 3h-1.5a4.5 4.5 0 0 1 4.5-4.5V9z"/></svg> -->
            <span class="text-white font-semibold group-hover:text-white">GitHub</span>
          </div>
        </a>
        
        <!-- Lien vers le blog
        <NuxtLink to="/blog" class="group frosted-glass hover:bg-white/10 transition-all duration-300 transform hover:-translate-y-1 block w-full py-3 rounded-xl shadow-lg">
          <div class="flex items-center justify-center space-x-2">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="currentColor"><path d="M20 3a1 1 0 0 0-1-1H5a1 1 0 0 0-1 1v18a1 1 0 0 0 1 1h14a1 1 0 0 0 1-1V3zm-2 2h-4v2h4V5zm-6 0H6v2h6V5zm6 4h-4v2h4V9zm-6 0H6v2h6V9zm6 4h-4v2h4v-2zm-6 0H6v2h6v-2zm-6 4v2h12v-2H6z"/></svg>
            <span class="text-white font-semibold group-hover:text-white">Aller au Blog</span>
          </div>
        </NuxtLink> -->
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

// Données réactives du profil
const profile = reactive({
  name: "m1kc3b",
  tagline: "Software developer",
  description: "I am a self-taught, passionate, and meticulous developer with a keen interest in low-level development, system programming, and embedded programming. My side projects include computer programming from scratch (assembler, VM, compiler and OS), microcontroller programming (bare-metal programming with Rust and Arduino), and AI-powered applications with OpenAI and LangChain.",
  calComUrl: "https://cal.com/m1kc3b",
  linkedinUrl: "https://www.linkedin.com/in/m1kc3b/",
  githubUrl: "https://github.com/m1kc3b"
});
</script>

<style scoped>
/* Les styles sont appliqués uniquement à ce composant */
.page-container {
  background-image: url('https://images.unsplash.com/photo-1534796502280-927163884ae0?q=80&w=1770&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D');
  background-size: cover;
  background-position: center;
  background-attachment: fixed;
  @apply text-white min-h-screen flex items-center justify-center p-4 sm:p-8;
}
.frosted-glass {
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  background-color: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
}
.pulse-border-animation {
  animation: pulse-border 2s infinite;
}
@keyframes pulse-border {
  0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 255, 255, 0.7); }
  70% { transform: scale(1.05); box-shadow: 0 0 0 10px rgba(255, 255, 255, 0); }
  100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 255, 255, 0); }
}
</style>
