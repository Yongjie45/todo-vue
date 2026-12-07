# ✨ Vue 3 全栈待办清单 - 前端 (Frontend)

这是一个基于 Vue 3 和 Vite 构建的现代前端应用。该项目与独立的 Node.js 后端 API 配合，实现了一个具备完整 CRUD（增删改查）功能的待办清单。

## 🚀 技术栈
- **核心框架**：Vue 3 (Composition API)
- **构建工具**：Vite
- **网络请求**：Axios
- **状态管理**：Vue `ref` 响应式系统
- **样式方案**：原生 CSS (多巴胺渐变风 / Scoped CSS 隔离)

## 📂 项目结构亮点
采用**组件化架构**，将页面拆分为高内聚、低耦合的模块：
- `TodoForm.vue`：负责处理用户输入与表单提交。
- `TodoList.vue`：负责接收数据并循环渲染列表。
- `TodoItem.vue`：负责单条任务的状态展示与操作触发。
- 使用 `Props` 向下传递数据，`Emit` 向上传递事件（单向数据流）。

## 🛠️ 本地运行指南
> 注意：运行此项目前，请确保对应的后端服务已启动。

1. 克隆仓库并安装依赖：
   ```bash
   git clone <git@github.com:Yongjie45/todo-vue.git>
   cd todo-vue
   npm install

2. 启动本地开发服务器：
   npm run dev

🔗 相关仓库
后端 API 仓库：[点击前往]
```bash
   <git@github.com:Yongjie45/todo-fullstack.git>

