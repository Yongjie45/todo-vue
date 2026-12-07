<template>
  <div class="app">
    <h1>✨ 今日份打勾清单 (组件化版)</h1>
    
    <!-- 1、💡 监听子组件发射的 'add' 事件，一旦触发，就执行老板的 addTodo 函数 -->
    <TodoForm @add="addTodo" />

    <!-- 2、💡 数据传给列表；接收列表发来的 'toggle' 和 'delete' 事件 -->
    <TodoList 
      :todos="todos" 
      @toggle="toggleTodo" 
      @delete="deleteTodo" 
    />
  </div>
</template>

<script setup>
// 引入建好的组件
import { ref, onMounted } from 'vue'
import axios from 'axios'
import TodoForm from './components/TodoForm.vue'
import TodoList from './components/TodoList.vue'

const API_URL = 'http://localhost:3000/api/todos'
const todos = ref([])

// 获取列表
const loadTodos = async () => {
  try {
    const res = await axios.get(API_URL)
    todos.value = res.data
  } catch (err) {
    console.error(err)
  }
}

// 页面加载时拉取
onMounted(() => {
  loadTodos()
})

const addTodo = async (text) => {
  try {
    await axios.post(API_URL, { text })
    loadTodos() // 提交成功后刷新列表
  } catch (err) {
    console.error(err)
  }
}

// 切换状态
const toggleTodo = async (id) => {
  try {
    await axios.put(`${API_URL}/${id}`)
    loadTodos()
  } catch (err) {
    console.error(err)
  }
}

// 删除任务
const deleteTodo = async (id) => {
  try {
    await axios.delete(`${API_URL}/${id}`)
    loadTodos()
  } catch (err) {
    console.error(err)
  }
}
</script>

<style>
/* 全局基础样式（不加 scoped，因为要作用于 body 和 #app） */
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;700&display=swap');

:root {
  --primary: #8b5cf6; 
  --primary-gradient: linear-gradient(135deg, #8b5cf6 0%, #ec4899 100%); 
  --bg-gradient: linear-gradient(135deg, #fdfbfb 0%, #ebedee 100%);
  --text-main: #334155;
}

* { box-sizing: border-box; }

body {
  font-family: "Nunito", "PingFang SC", "Microsoft YaHei", sans-serif;
  background: var(--bg-gradient);
  margin: 0;
}

#app {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  padding-top: 60px;
}

.app {
  width: 100%;
  max-width: 450px;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(10px); 
  padding: 35px 30px;
  border-radius: 24px; 
  box-shadow: 0 20px 40px rgba(139, 92, 246, 0.1), 0 5px 15px rgba(0, 0, 0, 0.03);
  border: 2px solid #fff;
}

h1 {
  text-align: center;
  font-size: 26px;
  color: var(--text-main);
  margin-top: 0;
  margin-bottom: 25px;
}
</style>