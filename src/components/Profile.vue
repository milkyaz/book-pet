<script setup lang="ts">

type Props = {
  name: string
}

const  {name} = defineProps<Props>();

</script>

<template>
  <img/>
   <div>Привет, {{name}}</div>
</template>

<style scoped>

</style>