<template>
  <div class="todo-container">
    <h2>📝 My Todo List</h2>
    <div class="input-section">
      <input v-model="newTask" placeholder="Enter a new task" @keyup.enter="addTask" />
      <button @click="addTask">Add Task</button>
    </div>

    <ul>
      <li v-for="(t, index) in tasks" :key="index">
        <span>{{ t.task }}</span>
        <button @click="deleteTask(index)">❌</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const tasks = ref([]);
const newTask = ref('');

const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push({ task: newTask.value, completed: false });
    newTask.value = '';
  }
};

const deleteTask = (inx) => {
  tasks.value.splice(inx, 1);
};
</script>

<style>
.todo-container {
  width: 400px;
  margin: 40px auto;
  background: #020202;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}
</style>