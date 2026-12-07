<template>
  <ul>
    <!-- 💡 循环渲染子组件，把每条数据传给孙组件；并接收孙组件的事件，原封不动传给大老板 -->
    <TodoItem 
      v-for="todo in todos" 
      :key="todo.id" 
      :todo="todo" 
      @toggle="emit('toggle', todo.id)" 
      @delete="emit('delete', todo.id)" 
    />
  </ul>
</template>

<script setup>
import TodoItem from './TodoItem.vue'

// 💡 接收Vue传下来的数组
defineProps({
  todos: {
    type: Array,
    required: true
  }
})

// 💡 声明接收TodoItem组件的事件，并向上发射（透传）
const emit = defineEmits(['toggle', 'delete'])
</script>

<style scoped>
ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
</style>