<!-- src/components/AddTodo.vue -->
<template>
  <form @submit.prevent="handleAdd" class="add-form">
    <input v-model="value" placeholder="What do you want to do today?" />
    <button type="submit">Add</button>
  </form>
</template>

<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits<{ (e: "add", text: string): void }>();
const value = ref("");

const handleAdd = () => {
  emit("add", value.value);
  value.value = "";
};
</script>
