<template>
  <!-- 1. 视图层：HTML 骨架 -->
  <div class="app">
    <h1>✨ 今日份打勾清单 (Vue版)</h1>
    
    <form @submit.prevent="addTodo">
      <!-- 💡 魔法指令 v-model：输入框的值和底下的 text 变量完全绑定 -->
      <input type="text" v-model="text" placeholder="输入新任务..." required>
      <button type="submit">发射 🚀</button>
    </form>

    <ul>
      <!-- 💡 魔法指令 v-for：循环渲染数组 -->
      <!-- 💡 动态绑定 :class：如果 todo.done 是 true，这个 li 就会自动加上 done 类名 -->
      <li v-for="todo in todos" :key="todo.id" :class="{ done: todo.done }">
        <!-- 💡 @click：点击执行对应函数，不需要再写 addEventListener 了 -->
        <span @click="toggleTodo(todo)">{{ todo.text }}</span>
        <button class="btn-del" @click="deleteTodo(todo)">删除</button>
      </li>
    </ul>
  </div>
</template>

<script setup>
// 1. 引入 Vue 的响应式函数和生命周期钩子
import { ref, onMounted } from 'vue'
import axios from 'axios'

const API_URL = 'http://localhost:3000/api/todos'

// 初始化为空数组，等会儿从后端拉取
const todos = ref([])
const text = ref('')

// 2. 从后端获取数据的函数 (GET)
const loadTodos = async () => {
  try {
    const res = await axios.get(API_URL)
    todos.value = res.data // axios 自动把后端返回的 JSON 放在了 res.data 里
  } catch (err) {
    alert('获取数据失败，请检查后端是否启动')
    console.error(err)
  }
}

// 3. 页面一加载，立刻去后端拿数据
// onMounted 是 Vue 的生命周期钩子，代表“组件挂载到页面上之后执行”
onMounted(() => {
  loadTodos()
})

// 4. 新增任务 (POST)
const addTodo = async () => {
  if (!text.value.trim()) return
  try {
    // 直接传对象，axios 自动帮你转 JSON 并加上请求头
    await axios.post(API_URL, { text: text.value })
    text.value = ''
    loadTodos() // 成功后重新拉取最新列表
  } catch (err) {
    console.error('添加失败', err)
  }
}

// 5. 切换状态 (PUT)
const toggleTodo = async (todo) => {
  try {
    await axios.put(`${API_URL}/${todo.id}`)
    loadTodos() // 成功后重新拉取
  } catch (err) {
    console.error('切换失败', err)
  }
}

// 6. 删除任务 (DELETE)
const deleteTodo = async (todo) => {
  try {
    await axios.delete(`${API_URL}/${todo.id}`)
    loadTodos() // 成功后重新拉取
  } catch (err) {
    console.error('删除失败', err)
  }
}
</script>

<style>
/* 3. 样式层：把你第一阶段写的 CSS 全部粘到这里，页面才会好看 */
/* 基础重置与全局字体 */
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;700&display=swap');

:root {
  --primary: #8b5cf6; 
  --primary-gradient: linear-gradient(135deg, #8b5cf6 0%, #ec4899 100%); 
  --bg-gradient: linear-gradient(135deg, #fdfbfb 0%, #ebedee 100%);
  --text-main: #334155;
}

* {
  box-sizing: border-box;
}

body {
  font-family: "Nunito", "PingFang SC", "Microsoft YaHei", sans-serif;
  background: var(--bg-gradient);
  min-height: 100vh;
  margin: 0;
  padding: 40px 20px;
  display: flex;
  justify-content: center;
}

/* 卡片 */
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
  letter-spacing: 1px;
}

/* 表单 */
form {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
}

input[type="text"] {
  flex: 1;
  padding: 14px 20px;
  border: 2px solid transparent;
  border-radius: 50px; 
  font-size: 15px;
  background-color: #f1f5f9;
  outline: none;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

input[type="text"]:focus {
  background-color: #fff;
  border-color: #c4b5fd;
  box-shadow: 0 0 0 4px rgba(139, 92, 246, 0.15);
}

button[type="submit"] {
  padding: 0 24px;
  background: var(--primary-gradient);
  color: white;
  border: none;
  border-radius: 50px; 
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease;
  box-shadow: 0 4px 15px rgba(236, 72, 153, 0.3); 
}

button[type="submit"]:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 6px 20px rgba(236, 72, 153, 0.4);
}
button[type="submit"]:active {
  transform: translateY(1px) scale(0.98);
}

/* 列表 */
ul {
  list-style: none; /* 干掉那个黑色小圆点 */
  padding: 0;
  margin: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 18px;
  background-color: #fff;
  border: 2px solid #f1f5f9;
  border-radius: 16px; 
  margin-bottom: 12px;
  transition: all 0.3s ease;
}

li:hover {
  border-color: #e2e8f0;
  transform: translateY(-2px);
  box-shadow: 0 8px 15px rgba(0, 0, 0, 0.04);
}

li span {
  flex: 1;
  font-size: 16px;
  color: var(--text-main);
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
}

/* 完成状态 */
li.done {
  background-color: #f8fafc;
  border-color: #f1f5f9;
}

li.done span {
  text-decoration: line-through;
  color: #94a3b8;
}

li.done span::before {
  content: "✅ ";
  margin-right: 8px;
}

.btn-del {
  background-color: transparent;
  color: #cbd5e1;
  border: none;
  font-size: 14px;
  font-weight: bold;
  cursor: pointer;
  transition: color 0.2s;
  padding: 5px;
}

.btn-del:hover {
  color: #ef4444; 
}

</style>