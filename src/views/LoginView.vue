<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-8 rounded shadow-md w-full max-w-md">
      <h2 class="text-2xl font-bold mb-6 text-center">Entrar</h2>
      <div v-if="errorMessage" class="mb-4 bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
        <strong class="font-bold">Erro: </strong>
        <span class="block sm:inline">{{ errorMessage }}</span>
      </div>
      <form @submit.prevent="login" class="space-y-4">
        <input
          v-model="form.email"
          type="email"
          placeholder="Email"
          class="w-full p-2 border rounded"
          required
        />
        <input
          v-model="form.password"
          type="password"
          placeholder="Senha"
          class="w-full p-2 border rounded"
          required
        />
        <button
          type="submit"
          class="w-full bg-blue-600 text-white py-2 rounded hover:bg-blue-700"
        >
          Login
        </button>
        <p class="text-sm text-center mt-4">
          Ainda não tem conta?
          <RouterLink to="/register" class="text-blue-600 hover:underline">Registrar</RouterLink>
        </p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import api from '../axios';

const router = useRouter();
const form = ref({
  email: '',
  password: ''
});

const errorMessage = ref('');
const login = async () => {
  try {
    errorMessage.value = '';
    const { data } = await api.post('/login', form.value);
    localStorage.setItem('token', data.token);
    router.push('/tasks');
  } catch (error) {
    if (error.response?.status === 422) {
      const messages = error.response.data.errors;
      const firstError = Object.values(messages)[0][0];
      errorMessage.value = firstError;
    } else {
      errorMessage.value = ' Usuário ou senha incorretos. Tente novamente. ';
    }
  }
};
</script>