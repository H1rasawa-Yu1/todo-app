<script setup>
import { ref,computed,watch } from 'vue'
import TodoFilter from './components/TodoFilter.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

const saved=localStorage.getItem('todos')
const todos = ref(saved? JSON.parse(saved) : [])
const newTodo = ref('')
const filter= ref('all')
const editingTodo=ref(null)


function addTodo() {
  todos.value.push({
    text: newTodo.value,
    done: false,
    id:Date.now()
  })
  newTodo.value = ''
}

function toggleTodo(todo) {
  todo.done = !todo.done
}

function removeTodo(todo) {
  const i=todos.value.indexOf(todo)
  todos.value.splice(i,1)
}
const filteredTodos = computed(() => {
  if(filter.value==='all'){
    return todos.value
  }else if(filter.value==='done'){
    return todos.value.filter(todo=>todo.done)
  }else if(filter.value==='undone'){
    return todos.value.filter(todo=>!todo.done)
  }
})
watch(todos,()=>{
  localStorage.setItem('todos',JSON.stringify(todos.value))
},{deep:true})
</script>

<template>
  <div class="todo-card">
    <h1>Todo 待办清单</h1>

    <!-- 输入区域 -->
    
    <TodoInput v-model="newTodo" @add="addTodo"/>

    <!-- 过滤区域：你来写三个过滤按钮 -->

    <TodoFilter v-model:filter="filter"/>

    <!-- 列表区域 -->

    <TodoList :todos="filteredTodos" v-model:editingTodo="editingTodo" @toggle="toggleTodo" @delete="removeTodo"/>

  </div>
</template>

<style scoped>
.todo-card {
  background: #fff;
  border-radius: 12px;
  padding: 32px;
  box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
}

h1 {
  text-align: center;
  font-size: 24px;
  margin-bottom: 24px;
  color: #1a1a1a;
}

</style>
