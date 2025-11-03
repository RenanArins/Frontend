<template>
  <div class="space-y-2">
    <TaskItem v-for="task in tasks" :key="task.id" :task="task" @updated="emit('updated')" />
  </div>
</template>

<script setup>
import TaskItem from './TaskItem.vue';
const props = defineProps({ tasks: Array });
const emit = defineEmits(['updated']);
</script>
