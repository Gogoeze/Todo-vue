<!-- src/App.vue -->
<template>
  <div class="app">
    <div class="container" v-if="user">
      <header class="header">
        <div class="header-top">
          <h1>Todos</h1>
          <div class="date">{{ new Date().toLocaleDateString() }}</div>
          <button @click="logout">Logout</button>
        </div>

        <AddTodo @add="addTodo" />

        <div class="filters">
          <input
            class="search"
            placeholder="Search todos..."
            v-model="query"
          />
          <div class="filter-buttons">
            <FilterButton
              :active="filter === 'all'"
              @click="filter = 'all'"
            >
              All
            </FilterButton>
            <FilterButton
              :active="filter === 'active'"
              @click="filter = 'active'"
            >
              Active
            </FilterButton>
            <FilterButton
              :active="filter === 'completed'"
              @click="filter = 'completed'"
            >
              Completed
            </FilterButton>
          </div>
          <div class="active-count">{{ activeCount }} active</div>
        </div>
      </header>

      <main>
        <div class="todos-box">
          <ul class="todo-list">
            <li v-if="filtered.length === 0" class="empty">
              No tasks found! — Add something to get started
            </li>
            <li
              v-for="t in filtered"
              :key="t.id"
              class="todo-item"
            >
              <label class="todo-label">
                <input
                  type="checkbox"
                  v-model="t.completed"
                  @change="toggle(t.id)"
                />
                <div class="todo-text">
                  <form
                    v-if="editingId === t.id"
                    @submit.prevent="commitEdit(t.id)"
                  >
                    <input
                      autofocus
                      v-model="editText"
                      @blur="commitEdit(t.id)"
                      class="edit-input"
                    />
                  </form>
                  <div v-else class="todo-content">
                    <div :class="{ completed: t.completed }">
                      {{ t.text }}
                    </div>
                    <div class="actions">
                      <button @click="startEdit(t)">Edit</button>
                      <button class="delete" @click="remove(t.id)">
                        Delete
                      </button>
                    </div>
                  </div>
                </div>
              </label>
            </li>
          </ul>

          <div class="bulk-actions">
            <div>{{ todos.length }} total</div>
            <div>
              <button @click="markAll(true)">Mark all done</button>
              <button @click="markAll(false)">Unmark all</button>
              <button class="delete" @click="clearCompleted">
                Clear completed
              </button>
            </div>
          </div>
        </div>
      </main>
    </div>

    <!-- show login if no user -->
    <Login v-else @login="onLogin" />
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from "vue";
import { onAuthStateChanged, signOut } from "firebase/auth";
import type { User } from "firebase/auth";
import { auth } from "./firebase";

import Login from "./components/Login.vue";
import AddTodo from "./components/AddTodo.vue";
import FilterButton from "./components/FilterButton.vue";

type Todo = {
  id: string;
  text: string;
  completed: boolean;
  createdAt: number;
};

const STORAGE_KEY = "ugomma_todos_v1";
const uid = () =>
  `${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 9)}`;

const user = ref<User | null>(null);

// watch login state
onMounted(() => {
  onAuthStateChanged(auth, (currentUser) => {
    user.value = currentUser;
  });
});

// todos
const todos = ref<Todo[]>([]);
const query = ref("");
const filter = ref<"all" | "active" | "completed">("all");
const editingId = ref<string | null>(null);
const editText = ref("");

// load from localStorage
onMounted(() => {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    todos.value = raw ? JSON.parse(raw) : [];
  } catch {
    todos.value = [];
  }
});

// persist to localStorage
watch(todos, () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(todos.value));
}, { deep: true });

// computed filters
const filtered = computed(() => {
  let list = todos.value;
  if (filter.value === "active")
    list = list.filter((t) => !t.completed);
  if (filter.value === "completed")
    list = list.filter((t) => t.completed);
  if (query.value.trim()) {
    const q = query.value.toLowerCase();
    list = list.filter((t) => t.text.toLowerCase().includes(q));
  }
  return list;
});

const activeCount = computed(
  () => todos.value.filter((t) => !t.completed).length
);

// actions
const addTodo = (text: string) => {
  const trimmed = text.trim();
  if (!trimmed) return;
  const next: Todo = {
    id: uid(),
    text: trimmed,
    completed: false,
    createdAt: Date.now(),
  };
  todos.value = [next, ...todos.value];
};

const toggle = (id: string) => {
  todos.value = todos.value.map((t) =>
    t.id === id ? { ...t, completed: !t.completed } : t
  );
};

const remove = (id: string) => {
  if (!window.confirm("Delete this task? This cannot be undone.")) return;
  todos.value = todos.value.filter((t) => t.id !== id);
};

const startEdit = (t: Todo) => {
  editingId.value = t.id;
  editText.value = t.text;
};

const commitEdit = (id: string) => {
  const trimmed = editText.value.trim();
  if (!trimmed) {
    todos.value = todos.value.filter((t) => t.id !== id);
  } else {
    todos.value = todos.value.map((t) =>
      t.id === id ? { ...t, text: trimmed } : t
    );
  }
  editingId.value = null;
  editText.value = "";
};

const clearCompleted = () => {
  if (!window.confirm("Remove all completed tasks?")) return;
  todos.value = todos.value.filter((t) => !t.completed);
};

const markAll = (done: boolean) => {
  todos.value = todos.value.map((t) => ({ ...t, completed: done }));
};

const logout = () => signOut(auth);

const onLogin = () => {
  // triggered after Login.vue emits
  // user state will be updated by onAuthStateChanged anyway
};
</script>

<style src="./assets/base.css"></style>
