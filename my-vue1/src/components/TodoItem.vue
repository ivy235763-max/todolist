<script setup>
defineProps({
  todo: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <li class="list-item" :class="{ done: todo.done }">
    <span class="checkbox">
      <svg v-if="todo.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
    </span>
    <span class="todo-text">{{ todo.text }}</span>
    <span class="tag" :class="`tag-${todo.tag}`">{{ todo.tag }}</span>
  </li>
</template>

<style scoped>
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
</style>