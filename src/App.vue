<script setup>
import TaskItem from './components/TaskItem.vue'

const tasks = [
  {
    id: 1,
    title: 'Купить продукты',
    text: 'Молоко, хлеб, яйца, бананы'
  },
  {
    id: 2,
    title: 'Сделать ДЗ по Vue',
    text: 'Создать список дел с компонентом TaskItem'
  },
  {
    id: 3,
    title: 'Погулять с собакой',
    text: 'Прогулка в парке не менее 30 минут'
  }
]
</script>

<template>
  <div class="app">
    <h1>Мои задачи и планы</h1>
    <div class="tasks">
      <TaskItem
        v-for="task in tasks"
        :key="task.id"
        :task="task"
      />
    </div>
  </div>
</template>

<style>
#app {
  font-family: Arial, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

.tasks {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 20px;
}
</style>