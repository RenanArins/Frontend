<template>
  <form @submit.prevent="submit" class="space-y-4">
    <input v-model="form.name" v-if="isRegister" placeholder="Nome" class="input" />
    <input v-model="form.email" placeholder="Email" class="input" />
    <input v-model="form.password" type="password" placeholder="Senha" class="input" />
    <button type="submit" class="btn">{{ isRegister ? 'Registrar' : 'Login' }}</button>
  </form>
</template>

<script setup>
import { ref } from 'vue';
import api from '../axios';
import { useRouter } from 'vue-router';

const props = defineProps({ isRegister: Boolean });
const form = ref({ name: '', email: '', password: '' });
const router = useRouter();

const submit = async () => {
  const endpoint = props.isRegister ? '/register' : '/login';
  const { data } = await api.post(endpoint, form.value);
  localStorage.setItem('token', data.token);
  router.push('/tasks');
};
</script>