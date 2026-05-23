<script setup>
defineProps(['filter'])
const emit=defineEmits(['update:filter'])

</script>

<template>
    <div class="filter-bar">
    <button
    :class="{ active: filter === 'all' }"
    @click="emit('update:filter', 'all')">全部</button>
    <button 
    :class="{ active: filter === 'done' }"
    @click="emit('update:filter', 'done')">已完成</button>
    <button 
    :class="{ active: filter === 'undone' }"
    @click="emit('update:filter', 'undone')">未完成</button>
    </div>
</template>

<style scoped>
.filter-bar {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
}

.filter-bar button {
  padding: 6px 16px;
  border: 1px solid #ddd;
  border-radius: 20px;
  background: #f5f5f5;
  font-size: 13px;
  cursor: pointer;
}

.filter-bar button.active {
  background: #4a90d9;
  color: #fff;
  border-color: #4a90d9;
}
</style>