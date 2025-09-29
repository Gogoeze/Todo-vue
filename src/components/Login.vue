<script setup lang="ts">
import { ref } from 'vue'
import { signInWithEmailAndPassword } from 'firebase/auth'
import { auth } from '../firebase' // same import as React version

// props
defineProps<{ onLogin: () => void }>()

const email = ref('')
const password = ref('')
const error = ref('')

async function handleLogin(e: Event) {
  e.preventDefault()
  try {
    await signInWithEmailAndPassword(auth, email.value, password.value)
    error.value = ''
    // call the parent callback
    // in Vue we emit events instead of directly calling props functions
    // so we’ll emit "login" event to parent
    emit('login')
  } catch (err: any) {
    error.value = err.message
  }
}
</script>

<template>
  <div class="login-container">
    <form @submit="handleLogin" class="login-form">
      <h1>Login</h1>
      <p v-if="error" class="error">{{ error }}</p>

      <input
        type="email"
        placeholder="Email"
        v-model="email"
      />
      <input
        type="password"
        placeholder="Password"
        v-model="password"
      />

      <button type="submit">Login</button>
    </form>

    <p class="mt-4 text-sm text-gray-500">
      For testing use. <br />
      <strong>Email:</strong> ugommaogali6@gmail.com <br />
      <strong>Password:</strong> AltSchool-Todo-App
    </p>
  </div>
</template>

<style scoped>
/* You can keep using base.css globally for styling 
   but you can also drop your login styles here for now */
</style>
