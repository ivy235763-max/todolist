<template>
  <footer class="footer">
    <div class="filters">
      <span class="filter active">全部</span>
      <span class="filter">进行中</span>
      <span class="filter">已完成</span>
    </div>
    <span class="clear">清除已完成</span>
  </footer>
</template>

<style scoped>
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