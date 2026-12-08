<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const menuOpen = ref(false)
watch(() => route.fullPath, () => { menuOpen.value = false })
</script>

<template>
  <div class="site-shell">
    <a class="skip-link" href="#main-content">Skip to content</a>
    <header class="site-header">
      <RouterLink class="brand" to="/" aria-label="Jaleigh Bemis, home">
        <span class="brand-mark">JB<span>.</span></span>
        <span class="brand-name">Jaleigh Bemis</span>
      </RouterLink>
      <button class="menu-toggle" type="button" :aria-expanded="menuOpen" aria-controls="primary-nav" @click="menuOpen = !menuOpen">
        {{ menuOpen ? 'Close' : 'Menu' }} <span aria-hidden="true">{{ menuOpen ? '×' : '☰' }}</span>
      </button>
      <nav id="primary-nav" class="site-nav" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/portfolio">Projects</RouterLink>
        <RouterLink to="/contact" class="nav-contact">Contact <span aria-hidden="true">↗</span></RouterLink>
      </nav>
    </header>
    <main id="main-content"><RouterView /></main>
    <footer class="site-footer">
      <span>© {{ new Date().getFullYear() }} Jaleigh Bemis</span>
      <span>Built with Vue 3 & a curiosity for what's next.</span>
      <a href="https://github.com/jaleighbemis" target="_blank" rel="noopener noreferrer">GitHub <span aria-hidden="true">↗</span></a>
    </footer>
  </div>
</template>