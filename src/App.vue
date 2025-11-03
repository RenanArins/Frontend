<template>
  <div class="min-h-screen bg-gray-100 text-gray-900">
    <main class="p-4">
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router';
import { computed } from 'vue';

const router = useRouter();
const isAuthenticated = computed(() => !!localStorage.getItem('token'));

const logout = () => {
  localStorage.removeItem('token');
  router.push('/login');
};
</script>

<style>
/* Você pode adicionar estilos globais aqui se quiser */
</style>
