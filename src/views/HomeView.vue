<script setup>
import { useTodoStore } from '@/stores/todo'
import { onMounted, ref } from 'vue'
import { RouterLink } from 'vue-router'

const todoStore = useTodoStore()
const todoText = ref('')
const loadingChk = ref(false)

onMounted(async () => {
  loadingChk.value = true
  await todoStore.loadTodos()
  loadingChk.value = false
})

const addTodo = async (todoText) => {
  if (!todoText) return
  await todoStore.addTodo(todoText)
  todoText.value = ''
}

const removeTodo = async (id) => {
  const isConfirmed = window.confirm("ลบใช่มั้ยยยยยยยยยยย!")
  if (!isConfirmed) return
  await todoStore.removeTodo(id)
  todoStore.list = todoStore.list.filter(todo => todo.id !== id)
}
</script>

<template>
  <div class="mx-auto mt-10 p-6 max-w-7xl rounded-xl shadow-lg bg-[#7c98cb] text-white">
    <h1 class="text-3xl font-bold mb-6 text-center text-[#10367D]">Todo List</h1>

    <div class="flex gap-3 mb-5">
      <input type="text" v-model="todoText" class="flex-1 bg-gray-800 border border-gray-700 rounded-xl px-4 py-2" />
      <button @click="addTodo(todoText)"
        class="bg-[#5185e7] hover:bg-[#10367D] text-white px-5 py-2 rounded-xl shadow-md transition duration-300 font-semibold">Add</button>
    </div>

    <h2 v-if="loadingChk" class="text-gray-200 text-center mb-4 animate-pulse">Loading...</h2>

    <ul class="space-y-3">
      <li v-for="todo in todoStore.list" :key="todo.id"
        class="flex justify-between items-center bg-[#10367D] px-4 py-3 rounded-xl shadow hover:shadow-xl  duration-300">

        <span class="flex-1 font-medium">{{ todo.name }} - <span class="font-bold text-cyan-400">{{ todo.status }}</span></span>

        <RouterLink :to="{ name: 'todo-edit', params: { id: todo.id } }" class="mr-2">
          <button class="bg-yellow-500 hover:bg-yellow-600 text-black px-4 py-1 rounded-xl shadow transition hover:scale-105 font-semibold">Edit</button>
        </RouterLink>
        <button @click="removeTodo(todo.id)" class="bg-red-500 hover:bg-red-600 text-white px-4 py-1 rounded-xl shadow transition hover:scale-105 font-semibold">Delete</button>
      </li>
    </ul>
  </div>
</template>
