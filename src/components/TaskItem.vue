<template>
  <li class="border-b pb-4 rounded-md overflow-hidden bg-white">
    <div :class="task.completed ? 'bg-green-300' : 'opacity-100'" class="p-4 rounded flex flex-col sm:flex-row sm:justify-between sm:items-center gap-2">
      <div>
        <h3 class="font-semibold text-base sm:text-lg wrap-break-word">{{ task.title }}</h3>
        <p class="text-sm text-gray-600 wrap-break-word">{{ task.description }}</p>
      </div>
    </div>
    <div class="flex flex-col sm:flex-row sm:items-center gap-2 mt-2">
      <button
        v-if="!task.completed"
        @click="$emit('complete', task.id)"
        class="order-2 flex items-center gap-2 bg-green-500 text-white px-4 py-2 rounded-full shadow hover:bg-green-600 transition duration-300 ease-in-out"
      >
        Concluir
      </button>
      <button
        v-show="!task.completed"
        @click="$emit('edit', task)"
        class="order-2 flex items-center gap-2 bg-blue-500 text-white px-4 py-2 rounded-full shadow hover:bg-blue-600 transition duration-300 ease-in-out"
      >
        Editar
      </button>
      <button
        @click="$emit('delete', task.id)"
        class="order-2 flex items-center gap-2 bg-red-500 text-white px-4 py-2 rounded-full shadow hover:bg-red-600 transition duration-300 ease-in-out"
      >
        Excluir
      </button>
    </div>
    
    <!-- Formulário de edição -->
    <div v-if="editingTask?.id === task.id" class="mt-4">
      <input
        v-model="editingTask.title"
        class="w-full p-2 border rounded mb-2"
      />
      <p v-if="validationErrors?.title" class="text-sm text-red-600 mt-1">
        {{ validationErrors.title[0] }}
      </p>
      <textarea
        v-model="editingTask.description"
        class="w-full p-2 border rounded mb-2"
        rows="2"
      ></textarea>
      <div class="flex flex-col sm:flex-row gap-2">
        <button
          @click="$emit('update')"
          class="bg-blue-600 text-white px-3 py-1 rounded hover:bg-blue-700 w-full sm:w-auto"
        >
          Salvar
        </button>
        <button
          @click="$emit('cancel')"
          class="text-gray-500 hover:underline text-sm w-full sm:w-auto"
        >
          Cancelar
        </button>
      </div>
    </div>
  </li>
</template>

<script setup>
  import { defineProps, defineEmits } from 'vue';

  const props = defineProps({
    task: Object,
    editingTask: Object,
    validationErrors: Object
  });

  const emit = defineEmits(['edit', 'cancel', 'update', 'complete', 'delete']);
</script>