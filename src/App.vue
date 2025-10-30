<template>
  <div>
    <h1>Список дел</h1>
    <div class="tasks">
      <TaskItem 
        v-for="task in tasks" 
        :key="task.id"  
        :task="task"
       >
    </TaskItem>
    </div>
  </div>
</template>

<script setup lang="ts">
import TaskItem from "./components/TaskItem.vue";

const tasks = [
  { id: "1", title: "Какое-то дело", text: "Описание что нужно сделать для этого дела" },
  { id: "2", title: "Какое-то дело", text: "Описание что нужно сделать для этого дела" },
  { id: "3", title: "Какое-то дело", text: "Описание что нужно сделать для этого дела" },
];
</script>

<style>
.tasks {
  display: flex;
  gap: 16px;
  flex-direction: column;
}
</style>
