<script setup>
const model=defineModel()
const emit=defineEmits(['add'])
</script>

<template>
   <div class="input-area">
      <input v-model="model" type="text" placeholder="请输入待办事项" @keyup.enter="emit('add')"/>
      <button @click="emit('add')">添加</button>
    </div>
</template>

<style scoped>
.input-area {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
}

.input-area input {
  flex: 1;
  padding: 10px 14px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 15px;
  outline: none;
}

.input-area input:focus {
  border-color: #4a90d9;
}

.input-area button {
  padding: 10px 20px;
  background: #4a90d9;
  color: #fff;
  border: none;
  border-radius: 8px;
  font-size: 15px;
  cursor: pointer;
}
</style>