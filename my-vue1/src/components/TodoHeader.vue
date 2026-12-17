<script setup>
defineProps({
  pending: {
    type: Number,
    required: true,
  },
  done: {
    type: Number,
    required: true,
  },
})
</script>

<template>
  <header class="header">
    <h1 class="title">My Todo List</h1>
    <p class="subtitle">{{ pending }} 项待完成 · {{ done }} 项已完成</p>
  </header>
</template>

<style scoped>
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
</style>