<script setup lang="ts">
import Profile from "@/components/Profile.vue";
</script>

<template>
  <div class="app">
    <nav class="nav">
      <Profile name="Daniil" />
    </nav>
    <main>Контент</main>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  min-height: calc(100vh - 140px);
  gap: 200px;
}
</style>
