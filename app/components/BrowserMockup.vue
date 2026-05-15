<template>
  <div :class="['browser', { compact }]">
    <div class="browser-top" aria-hidden="true">
      <span></span>
      <span></span>
      <span></span>
    </div>
    <img :src="image" alt="" />
  </div>
</template>

<script setup lang="ts">
defineProps<{
  image: string
  compact?: boolean
}>()
</script>
