# 单位列表管理系统

## 项目介绍

这是一个基于Vue 3和Element Plus开发的单位列表管理系统，支持Excel导入/导出、数据搜索、分页和多工作表管理等功能。

## 功能特性

- ✅ Excel导入功能（支持多工作表）
- ✅ 数据合并和去重
- ✅ 工作表切换
- ✅ 单位名称模糊搜索
- ✅ 分页浏览
- ✅ 本地存储

## 技术栈

- Vue 3
- Element Plus
- Vite
- XLSX (Excel处理)

## 安装和运行

### 安装依赖

```bash
npm install
```

### 开发模式运行

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

## 部署到码云

### 步骤1：创建码云仓库

1. 登录码云账号
2. 访问 https://gitee.com/dawuhua/bank_manager
3. 如果仓库不存在，创建一个新仓库

### 步骤2：上传构建文件

1. 进入仓库页面
2. 点击"上传文件"按钮
3. 上传以下文件和目录：
   - dist/index.html
   - dist/assets/ 目录
   - package.json
   - vite.config.js
   - README.md

### 步骤3：启用码云Pages

1. 进入仓库设置
2. 找到"Pages"选项
3. 启用Pages服务
4. 配置构建命令为 `npm run build`
5. 配置输出目录为 `dist`
6. 保存配置

### 步骤4：访问网站

部署完成后，您可以通过码云提供的访问地址访问应用。

## 项目结构

```
yh_manger/
├── dist/            # 构建输出目录
├── src/             # 源代码目录
│   ├── App.vue      # 主应用组件
│   └── main.js      # 应用入口
├── main.js          # Electron主进程文件
├── preload.js       # Electron预加载脚本
├── index.html       # HTML模板
├── vite.config.js   # Vite配置文件
├── package.json     # 项目配置和依赖
└── README.md        # 项目说明
```

## 使用说明

1. **导入Excel**：点击"导入Excel"按钮，选择Excel文件
2. **选择工作表**：在下拉菜单中选择要查看的工作表
3. **搜索数据**：在搜索框中输入单位名称关键词
4. **分页浏览**：使用分页控件切换页面

## 注意事项

- 导入的Excel文件应包含以下列：
  - 一级分行 (first_level_branch)
  - 二级分行 (second_level_branch)
  - 单位全称 (unit_name)
  - 单位账号 (account_number)
  - 单位性质 (unit_nature)
  - 单位所属行业 (industry)
  - 统一社会信用代码 (unified_social_credit_code)
  - 准入时间 (approval_date)
  - 状态 (status)
  - 当前操作 (current_operation)

- 系统会自动去重，使用单位账号和单位全称作为唯一标识
