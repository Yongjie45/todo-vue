<template>
    <!-- 表单提交时触发 handleSubmit -->
    <form @submit.prevent="handleSubmit">
        <input type="text" v-model="text" placeholder="输入新任务..." required>
        <button type="submit">发射 🚀</button>
    </form>
</template>

<script setup>
import { ref } from 'vue'

// 输入框绑定的变量
const text = ref('')

// 💡 定义向父组件发射的事件，事件名叫 'add'
const emit = defineEmits(['add'])

const handleSubmit = () => {
  if (!text.value.trim()) return
  
  // 💡 核心：告诉父组件 "我触发了 add 事件，并把 text 传给你"
  emit('add', text.value)
  
  // 清空输入框
  text.value = ''
}
</script>

<style scoped>
/* 💡 scoped 表示这里的样式只在当前组件生效 */
form { display: flex; gap: 10px; margin-bottom: 25px; }
input[type="text"] {
  flex: 1;
  padding: 14px 20px;
  border: 2px solid transparent;
  border-radius: 50px; 
  font-size: 15px;
  color: var(--text-main);
  background-color: #f1f5f9;
  outline: none;
  transition: all 0.3s ease;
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
button[type="submit"]:hover { transform: translateY(-2px) scale(1.02); }
button[type="submit"]:active { transform: translateY(1px) scale(0.98); }
</style>