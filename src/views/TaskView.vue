<template>
  <!-- Cabeçalho com título e botão de sair -->
  <header class="bg-linear-to-r from-blue-700 via-sky-500 to-cyan-400 text-white shadow-lg px-6 py-4 flex flex-col sm:flex-row justify-between items-center gap-4 rounded-b-lg">
    <div class="flex items-center gap-3">
      <svg xmlns="http://www.w3.org/2000/svg" class="h-7 w-7 text-white" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m2 0a2 2 0 100-4H7a2 2 0 100 4h10zm0 0a2 2 0 100 4H7a2 2 0 100-4h10z" />
      </svg>
      <h1 class="text-2xl font-bold tracking-wide">Task Manager</h1>
    </div>

    <button
      v-if="isAuthenticated"
      @click="logout"
      class="flex items-center gap-2 bg-white text-red-700 px-4 py-2 rounded-full shadow hover:bg-red-100 transition duration-300 ease-in-out"
    >
      <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a2 2 0 01-2 2H7a2 2 0 01-2-2V7a2 2 0 012-2h4a2 2 0 012 2v1" />
      </svg>
      Sair
    </button>
  </header>
  <div class="min-h-screen bg-gray-100 p-4 sm:p-6">
    <div class="max-w-2xl mx-auto bg-white p-4 sm:p-6 rounded shadow">
      <h2 class="text-lg font-bold mb-2">Cadastrar Tarefas</h2>
      
      <!-- Formulário para nova tarefa -->
      <form @submit.prevent="createTask" class="space-y-4 mb-6">
        <div>
          <h4 class="test-lg font-semibold mb-2">Título da Tarefa</h4>
          <!-- Alerta de erro para título duplicado -->
          <div v-if="createErrors.title" class="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded mb-2">
            <strong class="font-bold">Erro: </strong>
            <span class="block sm:inline">{{ createErrors.title[0] }}</span>
          </div>          
          <input
            v-model="form.title"
            type="text"
            placeholder="Digite o título da tarefa"
            class="w-full p-2 border rounded"
            required
          />
        </div>
        <div>
          <h4 class="text-lg font-semibold mb-2">Descrição da Tarefa</h4>
          <textarea
            v-model="form.description"
            placeholder="Descreva a tarefa"
            class="w-full p-2 border rounded"
            rows="3"
            required
          ></textarea>
        </div>
        <button
          type="submit"
          class="order-2 flex items-center gap-2 bg-green-500 text-white px-4 py-2 rounded-full shadow hover:bg-green-600 transition duration-300 ease-in-out"
        >
          Criar Tarefa
        </button>
      </form>
    </div>  
      <!-- Lista de tarefas -->
      <div class="max-w-2xl mx-auto bg-white p-6 rounded shadow mt-6">
      <h2 class="text-2xl font-bold mb-4">Minhas Tarefas</h2>
      <ul v-if="tasks.length > 0" class="space-y-4">
        <TaskItem
          v-for="task in tasks"
          :key="task.id"
          :task="task"
          :editing-task="editingTask"
          :validation-errors="editErrors"
          @edit="startEdit"
          @cancel="cancelEdit"
          @update="updateTask"
          @complete="markAsCompleted"
          @delete="deleteTask"
        />
      </ul>
      <p v-else class="text-gray-500">Nenhuma tarefa cadastrada.</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import api from '../axios';
import TaskItem from '../components/TaskItem.vue';

const router = useRouter();
const tasks = ref([]);
const form = ref({
  title: '',
  description: ''
});
const isAuthenticated = ref(!!localStorage.getItem('token'));

const editingTask = ref(null);

// Mostrar taferas do usuario autenticado
const fetchTasks = async () => {
  try {
    const { data } = await api.get('/tasks');
    tasks.value = data;
  } catch (error) {
    console.error('Erro ao buscar tarefas:', error);
    if (error.response?.status === 401) {
      router.push('/login');
    }
  }
};

// Criar nova tarefa
const createErrors = ref({});
const createTask = async () => {
  createErrors.value = {};
  try {
    const { data } = await api.post('/tasks', {
      ...form.value,
      completed: false
    });
    tasks.value.push(data);
    form.value.title = '';
    form.value.description = '';
  } catch (error) {
      if (error.response?.status === 422) {
        createErrors.value = error.response.data.errors || {};
      } else {
        console.error('Erro ao atualizar tarefa:', error);
      }
    }
};
//Deletar tarefa
const deleteTask = async (id) => {
  try {
    await api.delete(`/tasks/${id}`);
    tasks.value = tasks.value.filter(task => task.id !== id);
  } catch (error) {
    console.error('Erro ao excluir tarefa:', error);
  }
};

const startEdit = (task) => {
  editingTask.value = { ...task };
};

const cancelEdit = () => {
  editingTask.value = null;
};
// Atualizar tarefa
const editErrors = ref({});
const updateTask = async () => {
  editErrors.value = {};
  try {
    const { id, title, description } = editingTask.value;
    const { data } = await api.put(`/tasks/${id}`, { title, description });
    const index = tasks.value.findIndex(t => t.id === id);
    if (index !== -1) tasks.value[index] = data;
    editingTask.value = null;
  } catch (error) {
  if (error.response?.status === 422) {
      editErrors.value = error.response.data.errors || {};
    } else {
      console.error('Erro ao atualizar tarefa:', error);
    }
  }
};

// Marcar tarefa como concluída
const markAsCompleted = async (id) => {
  try {
    const { data } = await api.put(`/tasks-completed/${id}`, { completed: true });
    const index = tasks.value.findIndex(t => t.id === id);
    if (index !== -1) tasks.value[index] = data;
  } catch (error) {
    console.error('Erro ao marcar como concluída:', error);
  }
};

const logout = () => {
  localStorage.removeItem('token');
  router.push('/login');
};
onMounted(fetchTasks);
</script>