<script setup>
import { onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useTodoStore } from '@/stores/todo'

const todoStore = useTodoStore()
const route = useRoute()
const router = useRouter()

onMounted(async () => {
  await todoStore.loadTodo(route.params.id)
  console.log(todoStore.selectedTodo)
})

const saveTodo = async () => {
  await todoStore.editTodo(todoStore.selectedTodo.id, {
    name: todoStore.selectedTodo.name,
    status: todoStore.selectedTodo.status
  })
  router.push('/')
}
</script>

<template>
  <div>
    <h2>Edit Todo</h2>
    <div>
      Name:
      <input type="text" v-model="todoStore.selectedTodo.name" />
    </div>
    <div>
      Status:
      <select v-model="todoStore.selectedTodo.status">
        <option v-for="status in todoStore.statuses" :key="status" :value="status">
          {{ status }}
        </option>
      </select>
    </div>
    <button @click="saveTodo">Save</button>
  </div>
</template>
