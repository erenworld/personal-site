<script lang="ts" setup>
import siteConfig from '../site-config'
</script>

<template>
  <footer class="w-full px-6 pt-4 pb-12 max-w-3xl mx-auto">
    <div class="mb-6 flex flex-wrap gap-x-4 gap-y-2">

      <a v-for="link in siteConfig.footerPageLinks" :href="link.href" class="prose-link flex items-center">
        <span>{{ link.text }}</span>
      </a>
      <a v-for="link in siteConfig.footerNavLinks" :href="link.href" target="_blank" rel="noopener noreferrer"
        class="prose-link flex items-center">
        <span>{{ link.text }}</span>
      </a>

    </div>
    <div class="flex items-center gap-2 text-main">
      <a href="https://teknetwork.vercel.app/#erenkad.com?nav=prev" class="prose-link"
        aria-label="Previous site in the Epitech CS Webring">←</a>
      <a href="https://teknetwork.vercel.app/#erenkad.com" target="_blank" rel="noopener noreferrer"
        aria-label="Epitech CS Webring">
        <img src="https://teknetwork.vercel.app/icon.black.svg" alt="Epitech CS Webring"
          class="block w-16 h-auto op-80 dark:hidden" />
        <img src="https://teknetwork.vercel.app/icon.white.svg" alt="Epitech CS Webring"
          class="hidden w-16 h-auto op-80 dark:block" />
      </a>
      <a href="https://teknetwork.vercel.app/#erenkad.com?nav=next" class="prose-link"
        aria-label="Next site in the Epitech CS Webring">→</a>
    </div>
  </footer>
</template>