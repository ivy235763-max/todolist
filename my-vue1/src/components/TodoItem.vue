<script setup>
import { ref, nextTick } from 'vue'

const props = defineProps({
  todo: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['update'])

const editing = ref(false)
const editText = ref('')
const inputRef = ref(null)

const startEdit = () => {
  editing.value = true
  editText.value = props.todo.text
  nextTick(() => {
    inputRef.value?.focus()
    inputRef.value?.select()
  })
}

const saveEdit = () => {
  if (!editing.value) return
  const value = editText.value.trim()
  editing.value = false
  if (value && value !== props.todo.text) {
    emit('update', props.todo.id, value)
  }
}

const cancelEdit = () => {
  editing.value = false
}
</script>

<template>
  <li class="list-item" :class="{ done: todo.done, editing }">
    <span class="checkbox">
      <svg v-if="todo.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="20 6 9 17 4 12" />
      </svg>
    </span>

    <template v-if="editing">
      <input
        ref="inputRef"
        class="edit-input"
        type="text"
        v-model="editText"
        @keyup.enter="saveEdit"
        @keyup.escape="cancelEdit"
        @blur="saveEdit"
      />
    </template>
    <template v-else>
      <span class="todo-text" @dblclick="startEdit">{{ todo.text }}</span>
    </template>

    <span class="tag" :class="`tag-${todo.tag}`">{{ todo.tag }}</span>
    <button class="delete-btn" title="删除" @click="handleDelete">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="18" y1="6" x2="6" y2="18" />
        <line x1="6" y1="6" x2="18" y2="18" />
      </svg>
    </button>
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
}

.list-item:hover {
  transform: translateX(4px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.list-item.editing {
  box-shadow: 0 0 0 2px rgba(138, 92, 240, 0.4);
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
  cursor: pointer;
}

.edit-input {
  flex: 1;
  border: none;
  background: transparent;
  font-size: 15px;
  color: #333350;
  outline: none;
  padding: 0;
}

.edit-input {
  flex: 1;
  border: none;
  background: transparent;
  font-size: 15px;
  color: #333350;
  outline: none;
  padding: 0;
}

.tag {
  font-size: 12px;
  padding: 3px 10px;
  border-radius: 20px;
  font-weight: 500;
  flex-shrink: 0;
}

.tag-学习 { background: #e8f5ff; color: #3b82f6; }
.tag-项目 { background: #fce7f3; color: #ec4899; }
.tag-习惯 { background: #dcfce7; color: #22c55e; }
.tag-生活 { background: #fef3c7; color: #f59e0b; }
.tag-工作 { background: #ede9fe; color: #8b5cf6; }
.tag-待分类 { background: #f3f4f6; color: #6b7280; }

.delete-btn {
  margin-left: 8px;
  width: 26px;
  height: 26px;
  border: none;
  background: transparent;
  border-radius: 6px;
  color: #c0c0d0;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: all 0.2s;
  padding: 0;
}

.list-item:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background: #fee2e2;
  color: #ef4444;
}

.delete-btn svg {
  width: 14px;
  height: 14px;
}

.tag-待分类 {
  background: #f3f4f6;
  color: #6b7280;
}
</style>