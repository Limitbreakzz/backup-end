<script setup>
import { onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useTodoStore } from '@/stores/todo'

const todoStore = useTodoStore()
const route = useRoute()
const router = useRouter()

onMounted(async () => {
  await todoStore.loadTodo(route.params.id)
})

const saveTodo = async () => {
  await todoStore.editTodo(todoStore.selectedTodo.id, {
    name: todoStore.selectedTodo.name,
    status: todoStore.selectedTodo.status,
  })
  router.push('/')
}
</script>

<template>
  <div class="fixed inset-0 flex items-center justify-center bg-gray-100">
    <div class="max-w-3xl w-full p-6 bg-[#7c98cb] rounded-xl shadow-xl text-white">
      <h2 class="text-3xl font-bold mb-6 text-center text-[#10367D]">Edit Todo</h2>

      <div v-if="todoStore.selectedTodo.id">
        <div class="mb-4">
          <label class="block mb-1 font-semibold text-[#10367D]">Name:</label>
          <input type="text" v-model="todoStore.selectedTodo.name"
            class="w-full bg-gray-800 border border-gray-700 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-cyan-400 placeholder-gray-400 shadow-sm" />
        </div>

        <div class="mb-6">
          <label class="block mb-1 font-semibold text-[#10367D]">Status:</label>
          <select v-model="todoStore.selectedTodo.status"
            class="w-full bg-gray-800 border border-gray-700 rounded-xl px-4 py-2 focus:outline-none focus:ring-2 focus:ring-cyan-400 shadow-sm">
            <option v-for="status in todoStore.statuses" :key="status" :value="status">
              {{ status }}
            </option>
          </select>
        </div>

        <button @click="saveTodo"
          class="w-full bg-[#5185e7] hover:bg-[#10367D] text-white font-bold px-5 py-2 rounded-xl shadow-lg transition duration-300 font-semibold">Save</button>
      </div>

      <h2 v-else class="text-gray-200 text-center animate-pulse">Loading...</h2>
    </div>
  </div>
</template>
