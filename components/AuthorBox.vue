<template>
  <aside aria-label="About the author" class="mt-16 flex flex-col sm:flex-row items-center sm:items-start gap-6 p-6 border border-orange-500 rounded-2xl bg-white/40 dark:bg-blue-900/10 text-center sm:text-left">
    <img
      src="/images/pawelkucia.jpg"
      alt="Pawel Kucia"
      class="w-24 h-24 flex-shrink-0 rounded-full object-cover"
    />
    <div class="min-w-0">
      <p class="text-xl font-bold text-black dark:text-white">Pawel Kucia</p>
      <p class="text-sm text-gray-500 dark:text-gray-400 mb-3">Full Stack Software Engineer</p>
      <p class="text-gray-600 dark:text-gray-300">
        Full Stack Software Engineer passionate about creating beautiful and functional web applications, specializing in modern web technologies and cloud solutions.
      </p>
      <div class="flex gap-5 mt-4 justify-center sm:justify-start">
        <a
          v-for="social in socialLinks"
          :key="social.name"
          :href="social.url"
          :title="social.name"
          :aria-label="social.name"
          target="_blank"
          rel="noopener noreferrer"
          class="text-gray-600 dark:text-gray-300 hover:text-orange-600 dark:hover:text-orange-600 transition-colors"
        >
          <font-awesome-icon :icon="['fab', social.icon]" class="text-xl" />
        </a>
      </div>
    </div>
  </aside>
</template>

<script setup lang="ts">
const socialLinks = [
  { name: 'GitHub', icon: 'github', url: 'https://github.com/pawelkucia' },
  { name: 'LinkedIn', icon: 'linkedin', url: 'https://linkedin.com/in/pawelkucia' },
  { name: 'X (Twitter)', icon: 'twitter', url: 'https://x.com/pawelkucia' },
  { name: 'Instagram', icon: 'instagram', url: 'https://instagram.com/pawelkucia' },
  { name: 'Facebook', icon: 'facebook', url: 'https://facebook.com/pawelkucia.dev' }
]
</script>
