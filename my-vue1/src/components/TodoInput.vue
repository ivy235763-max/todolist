<template>
  <div class="input-bar">
    <span class="input-icon">+</span>
    <input class="input" type="text" placeholder="添加一个新的待办事项..." />
  </div>
</template>

<style scoped>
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
</style>