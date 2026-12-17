<script setup>
const todos = [
  { id: 1, text: '学习 Vue 3 基础知识', done: true, tag: '学习' },
  { id: 2, text: '完成 todolist 静态页面', done: true, tag: '项目' },
  { id: 3, text: '整理前端面试题笔记', done: false, tag: '学习' },
  { id: 4, text: '每日阅读技术文档 30 分钟', done: false, tag: '习惯' },
  { id: 5, text: '周末和朋友聚餐', done: false, tag: '生活' },
  { id: 6, text: '提交周报', done: false, tag: '工作' },
]
</script>

<template>
  <div class="page">
    <div class="container">
      <header class="header">
        <h1 class="title">My Todo List</h1>
        <p class="subtitle">{{ todos.filter(t => !t.done).length }} 项待完成 · {{ todos.filter(t => t.done).length }} 项已完成</p>
      </header>

      <div class="input-bar">
        <span class="input-icon">+</span>
        <input class="input" type="text" placeholder="添加一个新的待办事项..." />
      </div>

      <ul class="list">
        <li v-for="todo in todos" :key="todo.id" class="list-item" :class="{ done: todo.done }">
          <span class="checkbox">
            <svg v-if="todo.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="20 6 9 17 4 12" />
            </svg>
          </span>
          <span class="todo-text">{{ todo.text }}</span>
          <span class="tag" :class="`tag-${todo.tag}`">{{ todo.tag }}</span>
        </li>
      </ul>

      <footer class="footer">
        <div class="filters">
          <span class="filter active">全部</span>
          <span class="filter">进行中</span>
          <span class="filter">已完成</span>
        </div>
        <span class="clear">清除已完成</span>
      </footer>
    </div>
  </div>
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

.header {
  text-align: center;
  margin-bottom: 28px;
}

.title {
  margin: 0 0 8px;
  font-size: 28px;
  font-weight: 700;
  color: #1a1a2e;
  letter-spacing: -0.5px;
}

.subtitle {
  margin: 0;
  font-size: 14px;
  color: #8888a0;
}

.input-bar {
  display: flex;
  align-items: center;
  background: #f5f5fa;
  border-radius: 12px;
  padding: 0 16px;
  margin-bottom: 24px;
  transition: box-shadow 0.2s;
}

.input-bar:focus-within {
  box-shadow: 0 0 0 2px rgba(138, 92, 240, 0.3);
}

.input-icon {
  font-size: 20px;
  color: #aaa;
  margin-right: 10px;
  line-height: 1;
}

.input {
  flex: 1;
  border: none;
  background: transparent;
  padding: 14px 0;
  font-size: 15px;
  outline: none;
  color: #333;
}

.input::placeholder {
  color: #b0b0c0;
}

.list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.list-item {
  display: flex;
  align-items: center;
  padding: 14px 16px;
  background: #fafaff;
  border-radius: 12px;
  margin-bottom: 10px;
  transition: transform 0.15s, box-shadow 0.15s;
  cursor: pointer;
}

.list-item:hover {
  transform: translateX(4px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.list-item.done .todo-text {
  text-decoration: line-through;
  color: #b0b0c0;
}

.checkbox {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  border: 2px solid #d0d0e0;
  margin-right: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: all 0.2s;
}

.list-item.done .checkbox {
  background: linear-gradient(135deg, #8a5cf0, #6b8cf0);
  border-color: transparent;
  color: #fff;
}

.checkbox svg {
  width: 14px;
  height: 14px;
}

.todo-text {
  flex: 1;
  font-size: 15px;
  color: #333350;
}

.tag {
  font-size: 12px;
  padding: 3px 10px;
  border-radius: 20px;
  font-weight: 500;
  flex-shrink: 0;
}

.tag-学习 {
  background: #e8f5ff;
  color: #3b82f6;
}

.tag-项目 {
  background: #fce7f3;
  color: #ec4899;
}

.tag-习惯 {
  background: #dcfce7;
  color: #22c55e;
}

.tag-生活 {
  background: #fef3c7;
  color: #f59e0b;
}

.tag-工作 {
  background: #ede9fe;
  color: #8b5cf6;
}

.footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
  padding-top: 18px;
  border-top: 1px solid #eee;
}

.filters {
  display: flex;
  gap: 8px;
}

.filter {
  font-size: 13px;
  padding: 5px 12px;
  border-radius: 20px;
  color: #8888a0;
  cursor: pointer;
  transition: all 0.2s;
}

.filter:hover {
  color: #333350;
}

.filter.active {
  background: #f0ecff;
  color: #8a5cf0;
  font-weight: 600;
}

.clear {
  font-size: 13px;
  color: #8888a0;
  cursor: pointer;
  transition: color 0.2s;
}

.clear:hover {
  color: #ef4444;
}
</style>