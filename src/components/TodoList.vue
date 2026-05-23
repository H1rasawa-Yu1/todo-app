<script setup>
defineProps(['todos'])
const editingTodo=defineModel('editingTodo')
const emit=defineEmits(['toggle','delete'])

function startEditing(todo){
  editingTodo.value=todo
}

function finishEditing(){
  editingTodo.value=null
}
</script>

<template>
  <ul>
    <li
         v-for="todo in todos"
        :key="todo.id"
        :class="{ done: todo.done }"
        @click="emit('toggle',todo)"
      >
      <span v-if="editingTodo!==todo" @click.stop @dblclick.stop="startEditing(todo)">
         {{ todo.text }}
        </span>
        <input v-else v-model="todo.text"  @click.stop @keyup.enter="finishEditing" @blur="finishEditing" />
        <button @click.stop="emit('delete',todo)">❌</button>
    </li>
  </ul>
</template>

<style scoped>
ul {
  list-style: none;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 14px;
  border-bottom: 1px solid #f0f0f0;
  cursor: pointer;
  border-radius: 6px;
}

li:hover {
  background: #f9f9f9;
}

li.done {
  text-decoration: line-through;
  color: #999;
}

li button {
  background: none;
  border: none;
  font-size: 14px;
  cursor: pointer;
  padding: 4px 8px;
  border-radius: 4px;
}

li button:hover {
  background: #ffe0e0;
}
</style>