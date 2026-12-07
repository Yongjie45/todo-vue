<template>
  <!-- 💡 绑定动态类名，点击文字时触发 toggle 事件 -->
  <li :class="{ done: todo.done }">
    <span @click="emit('toggle')">{{ todo.text }}</span>
    <button class="btn-del" @click="emit('delete')">删除</button>
  </li>
</template>

<script setup>
// 💡 接收包工头传下来的单条任务数据
defineProps({
  todo: {
    type: Object,
    required: true
  }
})

// 💡 声明自己身上有两个事件可以发射
const emit = defineEmits(['toggle', 'delete'])
</script>

<style scoped>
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
  display: flex;
  align-items: center;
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