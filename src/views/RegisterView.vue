<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-100">
    <div class="bg-white p-8 rounded shadow-md w-full max-w-md">
      <h2 class="text-2xl font-bold mb-6 text-center">Criar Conta</h2>
      <div v-if="errorMessage" class="mb-4 bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
        <strong class="font-bold">Erro: </strong>
        <span class="block sm:inline">{{ errorMessage }}</span>
      </div>
      <form @submit.prevent="register" class="space-y-4">
        <input
          v-model="form.name"
          type="text"
          placeholder="Nome"
          class="w-full p-2 border rounded"
          required
        />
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
          Registrar
        </button>
        <p class="text-sm text-center mt-4">
          Já tem uma conta?
          <RouterLink to="/login" class="text-blue-600 hover:underline">Entrar</RouterLink>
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
  name: '',
  email: '',
  password: ''
});

const errorMessage = ref('');
const register = async () => {
  errorMessage.value = '';
  try {
    const { data } = await api.post('/register', form.value);
    localStorage.setItem('token', data.token);
    router.push('/tasks');
  } catch (error) {
      if (error.response?.status === 422) {
        const messages = error.response.data.errors;
        const firstError = Object.values(messages)[0][0];
        errorMessage.value = firstError;
      } else {
          errorMessage.value = ' Este email já está em uso.';
        }
    }
};
</script>