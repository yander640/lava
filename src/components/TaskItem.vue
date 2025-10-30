<template>
  <div class="task-item">
    <header>
      <div><b>{{ tasks.task.title }}</b></div>
    </header>
    <main>
      <div>{{tasks.task.text}}</div>
      <slot></slot>
    </main>
  </div>
</template>

<script setup lang="ts">
const tasks = defineProps<{
  task: { id: string; title: string; text: string };
}>();
</script>

<style>
.task-item {
  display: flex;
  gap: 4px;
  flex-direction: column;
  border: 1px solid #ccc;
  padding: 12px;
  border-radius: 8px;
}
</style>