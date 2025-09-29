<!-- src/components/FilterButton.vue -->
<template>
  <button
    @click="$emit('click')"
    :class="['filter-button', active ? 'active' : '']"
  >
    <slot />
  </button>
</template>

<script setup lang="ts">
defineProps<{ active?: boolean }>();
</script>
