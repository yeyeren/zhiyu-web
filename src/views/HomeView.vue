<script setup lang="ts">
import TheWelcome from '../components/TheWelcome.vue'
</script>

<template>
  <main>
    <h1 class="page-title">智遇 · 家教智能匹配</h1>
    <p class="page-subtitle">找到合适的家教老师，搭建顺畅的沟通桥梁</p>
    <TheWelcome />
  </main>
</template>

<style scoped>
.page-title {
  margin: 0 0 8px;
  font-size: 28px;
  font-weight: 700;
  color: var(--color-heading);
}

.page-subtitle {
  margin: 0 0 24px;
  color: var(--color-text);
  opacity: 0.8;
}
</style>
