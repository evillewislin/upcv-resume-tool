# UpCV - AI简历优化工具

基于 ClawJob Agent 架构的在线简历修改工具，通过专业简历 Agent 分析优化简历，帮助求职者提高面试成功率。

## 功能特性

- 📄 **多格式导入** - 支持 PDF、DOCX、TXT 简历文件上传解析
- 🤖 **AI 智能分析** - 基于 Claude/GPT 的简历深度分析，5维度评分
- ✏️ **在线编辑** - 可视化编辑器，所见即所得修改简历
- 🎯 **目标岗位匹配** - 输入目标JD，AI针对性优化关键词
- 📊 **ATS 友好** - 模拟ATS系统扫描，提升简历通过率
- 🔄 **一键改写** - STAR法则重写，量化成就表达
- 💾 **本地存储** - localStorage 持久化，无需后端

## 技术栈

- **前端**: React 18 + TypeScript + Vite + TailwindCSS
- **后端**: Express + TypeScript
- **AI Agent**: Claude 3.5 Sonnet (可切换 GPT-4)
- **存储**: localStorage (开发环境) + 可选 MongoDB (生产)

## 快速开始

### 1. 安装依赖
```bash
cd upcv-resume-tool
npm install
```

### 2. 配置环境变量
```bash
cp .env.example .env
# 填入你的 LLM API Key
LLM_API_KEY=your_api_key_here
LLM_MODEL=claude-3-5-sonnet-20241022  # 或 gpt-4o
```

### 3. 启动开发服务器
```bash
# 同时启动前后端
npm run dev

# 或分别启动
npm run dev:frontend  # http://localhost:3000
npm run dev:backend   # http://localhost:3001
```

### 4. 构建部署
```bash
npm run build
npm start
```

## API 接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/resume` | 获取简历列表 |
| GET | `/api/resume/:id` | 获取单份简历 |
| POST | `/api/resume` | 创建简历 |
| PUT | `/api/resume/:id` | 更新简历 |
| DELETE | `/api/resume/:id` | 删除简历 |
| POST | `/api/parse` | 解析上传文件 |
| POST | `/api/agent/analyze/:id` | AI分析简历 |
| POST | `/api/agent/optimize/:id` | AI优化简历 |
| POST | `/api/agent/rewrite/:id` | 改写指定段落 |
| GET | `/api/export/:id?format=md` | 导出简历 |

## Agent 分析维度

1. **内容质量 (30%)** - 信息完整性、逻辑性
2. **关键词匹配 (25%)** - ATS系统匹配度
3. **影响力量化 (20%)** - 数据化成果表达
4. **格式规范 (15%)** - 排版整洁度
5. **清晰度 (10%)** - 阅读体验

## 项目结构

```
upcv-resume-tool/
├── src/
│   ├── components/       # React组件
│   │   ├── FileUpload.tsx
│   │   ├── ScoreGauge.tsx
│   │   ├── ProgressBar.tsx
│   │   ├── Toast.tsx
│   │   └── LoadingOverlay.tsx
│   ├── pages/            # 页面
│   │   ├── Dashboard.tsx  # 简历列表
│   │   └── Editor.tsx     # 编辑器+Agent面板
│   ├── services/         # 服务层
│   │   ├── resumeAgent.ts      # AI Agent核心
│   │   ├── resumeAgentPrompts.ts # Prompt模板
│   │   ├── resumeParser.ts     # 文件解析
│   │   └── api.ts              # API封装
│   ├── types/            # TypeScript类型
│   │   └── resume.ts
│   ├── utils/            # 工具函数
│   │   └── resumeStore.ts    # 本地存储
│   ├── server/           # Express后端
│   │   └── index.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── package.json
├── vite.config.ts
├── tailwind.config.js
└── tsconfig.json
```

## 使用说明

1. **导入简历**: 首页点击"新建简历"，上传PDF/DOCX文件或使用示例简历
2. **AI分析**: 进入编辑器后切换到"AI优化"标签页，点击"开始AI分析"
3. **查看结果**: 左侧显示5维度评分、优势/待改进项、关键词分析
4. **应用改写**: 查看改写建议卡片，点击"应用此改写"或"全部应用"
5. **手动编辑**: 在"编辑"标签页可直接修改各字段内容
6. **导出**: 点击右上角"导出"下载Markdown版本（PDF/DOCX需集成专业库）

## 生产部署

1. 将 `resumeAgent.ts` 中的 `mockLLMResponse` 替换为真实的 LLM API 调用
2. 添加数据库支持（MongoDB/PostgreSQL）替代 localStorage
3. 集成真实文件解析库（mammoth for DOCX, pdfjs-dist for PDF）
4. 添加用户认证系统
5. 配置 CDN 和 HTTPS

## License

MIT
