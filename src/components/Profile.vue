<script setup lang="ts">

type Props = {
  name: string
}

const {name} = defineProps<Props>();

</script>

<template>
  <div class="profile-avatar">
    <img class="profile-avatar__image"/>
    <div><strong>Привет</strong>, {{ name }}</div>
  </div>

</template>

<style scoped>
.profile-avatar {
  display: flex;
  flex-direction: column;
  gap: 24px;
  font-size: 18px;
}
.profile-avatar__image {
  width: 80px;
  height: 80px;
}
</style>