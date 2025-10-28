<script setup lang="ts">
import TaskItem from './components/TaskItem.vue';

const tasks = [
  { _id: "1", title: "1", text: "пресс качат" },
  { _id: "2", title: "2", text: "т) бегит" },
  { _id: "3", title: "3", text: "турник" },
  { _id: "3", title: "4", text: "анжуманя" },
];

</script>

<template>
  <div class="tasks">
    <TaskItem v-for="task in tasks" :key="task._id" :task="task">
    </TaskItem>
  </div>
</template>

<style>
.tasks {
  display: flex;
  flex-direction: column;
  gap: 20px;
  justify-content: start;
}
</style>