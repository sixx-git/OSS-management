# OSS管理系统

## 项目介绍

本项目是一个基于Express.js和阿里云OSS开发的文件管理系统，主要用于管理和监控交通安全中的危险行为数据。系统提供了文件上传、下载、查看、删除等基本功能，同时具备危险行为记录的展示和分析能力。

## 功能特性

### 1. 文件管理功能
- **文件上传**：支持单个文件上传，包含进度显示
- **文件浏览**：树形结构浏览OSS文件系统
- **文件操作**：支持文件查看、下载和删除
- **文件夹管理**：创建文件夹，层级导航

### 2. 危险行为监控
- **危险记录展示**：按路段展示危险行为记录
- **多类型危险识别**：支持危险左转、A/B类逆行、机动车道骑行、快速骑行者靠近等多种危险行为类型
- **多媒体证据**：关联图片证据和文本记录

### 3. GPS数据管理
- **GPS文件列表**：查看和管理GPS数据文件
- **GPS数据获取**：获取具体GPS文件内容

### 4. AI分析功能
- **行为分析**：使用百度AI接口进行危险行为分析
- **用户画像生成**：基于危险行为记录生成用户画像报告

## 技术栈

### 后端
- Node.js + Express.js：Web服务器框架
- ali-oss：阿里云OSS客户端
- axios：HTTP请求库
- multer：文件上传中间件
- cors：跨域请求支持

### 前端
- HTML5 + CSS3 + JavaScript：基础Web技术
- 原生JavaScript：无框架实现的交互逻辑

## 项目结构

```
├── index.html           # 主页面 - OSS文件管理器
├── danger-monitor.html  # 危险行为监控页面
├── danger-map.html      # 危险行为地图页面
├── map.html             # 地图展示页面
├── statistics.html      # 统计分析页面
├── server.js            # 后端服务器代码
├── package.json         # 项目依赖配置
└── README.md            # 项目文档
```

## 安装与部署

### 1. 环境要求
- Node.js 12.x 或更高版本
- npm 6.x 或更高版本

### 2. 安装步骤

```bash
# 安装项目依赖
npm install

# 启动服务器
node server.js
```

服务器默认运行在 http://localhost:3006

## 使用指南

### 访问系统
1. 启动服务器后，在浏览器中访问 http://localhost:3006
2. 进入主页面后，可以开始管理OSS文件

### 文件管理
- **上传文件**：点击"选择文件"按钮，选择本地文件后点击"上传"
- **创建文件夹**：在文件夹名称输入框中输入名称，点击"创建文件夹"
- **浏览文件**：点击文件夹名称进入下一级目录，点击"../"返回上一级
- **文件操作**：对文件可以进行查看、下载和删除操作

### 危险行为监控
1. 访问 http://localhost:3006/danger-monitor
2. 系统会展示所有路段的危险行为记录
3. 点击路段记录可以查看该路段的危险行为类型
4. 点击具体的危险行为类型可以查看相关图片证据

### GPS数据查看
1. 通过API接口获取GPS文件列表
2. 选择具体文件查看详细GPS数据

## 配置说明

在server.js中配置阿里云OSS信息：

```javascript
const config = {
    accessKeyId: 'LTAI5tQbMoinNqwPE8271nFA',
    accessKeySecret: 'zC6HSkIH37XxyG2cBrQdM7hG5xZ66r',
    bucket: 'njupt1000',
    region: 'oss-cn-nanjing'
};
```

在AI分析功能中配置百度AI接口信息：

```javascript
const API_KEY = 'WUlNneA6sSBoz11Xq2DbujX7';
const SECRET_KEY = 'mmXBpgvKRwBtHq6FVhDByV72Aq2Vgwfl';
```

## 数据结构

### OSS文件结构
- `data/`：存放危险行为记录的主目录
  - `路段名称1/`：具体路段文件夹
    - 图片文件：危险行为的图片证据
    - `texts/`：存放文本记录的文件夹
      - 时间戳_危险行为类型.txt：详细的危险行为记录

- `images_and_gps/gps/`：存放GPS数据文件的目录
  - GPS数据文件.json

- `danger-records/`：危险记录JSON文件目录
  - 危险记录文件.json

## 注意事项

1. 请确保正确配置阿里云OSS的访问密钥和权限
2. 文件上传时请注意文件大小限制
3. 危险行为记录的图片和文本文件需要按照规定的命名格式存储
4. AI分析功能需要确保百度AI接口配置正确且可用

## 许可证

本项目仅供内部使用，请勿商用。