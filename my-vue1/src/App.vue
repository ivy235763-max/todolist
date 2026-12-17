<script setup>
import { ref, computed } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'
import TodoFooter from './components/TodoFooter.vue'

let nextId = 7
const todos = ref([
  { id: 1, text: '学习 Vue 3 基础知识', done: true, tag: '学习' },
  { id: 2, text: '完成 todolist 静态页面', done: true, tag: '项目' },
  { id: 3, text: '整理前端面试题笔记', done: false, tag: '学习' },
  { id: 4, text: '每日阅读技术文档 30 分钟', done: false, tag: '习惯' },
  { id: 5, text: '周末和朋友聚餐', done: false, tag: '生活' },
  { id: 6, text: '提交周报', done: false, tag: '工作' },
])

const pendingCount = computed(() => todos.value.filter(t => !t.done).length)
const doneCount = computed(() => todos.value.filter(t => t.done).length)

const handleAdd = (text) => {
  todos.value.push({ id: nextId++, text, done: false, tag: '待分类' })
}

const handleUpdate = (id, text) => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.text = text
}

const handleDelete = (id) => {
  const index = todos.value.findIndex(t => t.id === id)
  if (index !== -1) todos.value.splice(index, 1)
}
</script>

<template>
  <div class="page">
    <div class="container">
      <TodoHeader :pending="pendingCount" :done="doneCount" />
      <TodoInput @add="handleAdd" />
      <TodoList :todos="todos" @update="handleUpdate" @delete="handleDelete" />
      <TodoFooter />
    </div>
  </div>
  <h1>Todo List</h1>
</template>

<style scoped>
.page {
  min-height: 100vh;
  background: linear-gradient(135deg, #e0c3fc 0%, #8ec5fc 100%);
  display: flex;
  justify-content: center;
  padding: 60px 20px;
  box-sizing: border-box;
}

.container {
  width: 100%;
  max-width: 520px;
  background: #ffffff;
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
  padding: 40px 32px 28px;
}
</style>