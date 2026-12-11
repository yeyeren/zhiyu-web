<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="app-shell">
    <header class="app-header">
      <RouterLink class="brand" to="/">
        <span class="brand-mark">智</span>
        <span>智遇 · 家教智能匹配</span>
      </RouterLink>

      <nav class="app-nav">
        <RouterLink to="/">首页</RouterLink>
        <RouterLink to="/about">关于</RouterLink>
      </nav>
    </header>

    <main class="app-main">
      <RouterView />
    </main>
  </div>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 24px;
  height: 56px;
  border-bottom: 1px solid var(--color-border);
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  color: var(--color-heading);
  font-weight: 600;
}

.brand-mark {
  display: inline-grid;
  place-items: center;
  width: 28px;
  height: 28px;
  border-radius: 8px;
  background: hsla(160, 100%, 37%, 1);
  color: #fff;
  font-size: 14px;
}

.app-nav {
  display: flex;
  gap: 8px;
}

.app-nav a {
  padding: 6px 12px;
  border-radius: 6px;
  color: var(--color-text);
  font-size: 14px;
}

.app-nav a:hover {
  background: var(--color-background-soft);
}

.app-nav a.router-link-exact-active {
  color: hsl(160, 100%, 30%);
  background: hsla(160, 100%, 37%, 0.12);
  font-weight: 600;
}

.app-main {
  flex: 1;
  padding: 32px 24px;
}
</style>
