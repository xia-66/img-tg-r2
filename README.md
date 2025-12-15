# 📸 img-tg-r2 云端图床

一个现代化的云端图床应用，基于 Vue 3 + Element Plus + Node.js 开发，支持 Telegraph 和 Cloudflare R2 云存储，支持 Docker 一键部署。

## ✨ 功能特色

- 🚀 **简单易用** - 拖拽上传，一键操作
- 📱 **响应式设计** - 完美适配桌面和移动设备
- 🎨 **现代化界面** - Element Plus 组件库，美观大方
- 📋 **一键复制** - 快速复制图片链接
- 🗑️ **图片管理** - 支持删除、搜索、排序
- 🔍 **图片预览** - 大图预览模式
- 👨‍💼 **后台管理** - 管理员登录、统计信息、批量操作
- ⚡ **高性能** - Vue 3 Composition API + Vite 构建
- 🐳 **Docker 支持** - 一键部署，支持公网/本地环境自动检测
- 🌐 **智能 URL** - 自动检测公网 IP 或使用自定义域名
- ☁️ **云端存储** - Telegraph (Telegram Bot)、Cloudflare R2 云存储
- 🔄 **灵活切换** - 上传时可自由选择存储方式
- 🔗 **短链接** - 所有图片都使用短链接格式，简洁美观

## 🛠️ 技术栈

**后端:**

- Node.js + Express.js
- Multer (文件上传)
- JWT (身份认证)
- bcryptjs (密码加密)
- CORS (跨域支持)
- Sharp (图片处理)
- AWS SDK (Cloudflare R2)

**前端:**

- Vue 3 (Composition API)
- Element Plus (UI 组件库)
- Vue Router 4 (路由管理)
- Axios (HTTP 客户端)
- Vite (构建工具)

## 📦 快速开始

### 🐳 Docker 部署（推荐）

#### 1. 使用 Docker Hub 镜像

```bash
# 1. 创建项目目录
mkdir img-tg-r2 && cd img-tg-r2

# 2. 下载配置文件
curl -O https://raw.githubusercontent.com/yima8966216/img-tg-r2/main/docker-compose.yml

# 3. 启动服务（.env文件会自动生成）
docker-compose up -d

# 4. 访问应用
# 本地: http://127.0.0.1:33000
# 服务器: http://your-server-ip:33000
```

#### 2. 本地构建部署

```bash
# 1. 克隆项目
git clone https://github.com/yima8966216/img-tg-r2.git
cd img-tg-r2

# 2. 构建镜像
docker build -t img-tg-r2:latest .

# 3. 启动服务
docker-compose up -d
```

### 💻 传统部署

#### 1. 安装依赖

```bash
# 克隆项目
git clone https://github.com/yima8966216/img-tg-r2.git
cd img-tg-r2

# 安装依赖
npm install
```

#### 2. 启动服务

```bash
# 开发模式（同时启动前后端）
npm run dev

# 构建前端项目
npm run build

# 生产模式
npm start
```

#### 3. 访问应用

- **开发模式**: 前端 `http://127.0.0.1:5173`，后端 `http://127.0.0.1:33000`
- **生产模式**: `http://127.0.0.1:33000`

## 📁 项目结构

```
img-tg-r2/
├── server.js          # Express 服务器
├── package.json       # 项目配置
├── vite.config.js     # Vite 配置
├── index.html         # HTML 入口
├── src/               # Vue 源码
│   ├── main.js        # 应用入口
│   ├── App.vue        # 根组件
│   ├── router/        # 路由配置
│   ├── views/         # 页面组件
│   │   ├── Home.vue   # 首页
│   │   ├── Login.vue  # 登录页
│   │   └── Admin.vue  # 管理页
│   ├── components/    # 公共组件
│   │   ├── UploadArea.vue      # 上传组件
│   │   ├── ImageGallery.vue    # 图片展示
│   │   └── AdminImageGallery.vue # 管理员图片管理
│   └── utils/         # 工具函数
│       └── api.js     # API 接口
├── storage/           # 存储服务
│   ├── BaseStorage.js      # 存储基类
│   ├── TelegraphStorage.js # Telegraph云存储
│   ├── R2Storage.js        # Cloudflare R2云存储
│   ├── StorageManager.js   # 存储管理器
│   └── StorageConfig.js    # 存储配置管理
├── dist/              # 构建输出 (自动生成)
├── data/              # 数据目录 (自动生成)
│   ├── telegraph-index.json # Telegraph索引文件
│   ├── r2-index.json      # R2索引文件
│   └── storage-config.json # 存储配置文件
├── STORAGE_CONFIG.md  # 存储配置说明
└── README.md          # 项目说明
```

## 🖼️ 使用说明

### 存储方式选择

支持两种云存储方式，可在上传时自由切换：

1. **Telegraph (默认)** - 使用 Telegram Bot API 云存储
   - ✅ 完全免费
   - ✅ 无容量限制
   - ✅ 短链接格式：`/tg/shortId.ext`
   - ⚠️ 需要配置 Telegram Bot

2. **Cloudflare R2** - 企业级对象存储
   - ✅ 高速稳定
   - ✅ 免费额度充足（10GB/月）
   - ✅ 短链接格式：`/r2/shortId.ext`
   - ⚠️ 需要 Cloudflare 账号

详细配置请查看 [存储配置文档](STORAGE_CONFIG.md)

### 上传图片

1. **选择存储方式**: 在上传区域顶部选择存储方式
2. **拖拽上传**: 直接将图片拖拽到虚线区域
3. **点击上传**: 点击"选择图片"按钮选择文件
4. **批量上传**: 支持同时选择多张图片
5. **最近上传**: 首页显示当前会话的最近上传记录

### 图片管理

- **管理入口**: 点击导航栏"图片管理"或"后台管理"
- **查看大图**: 点击图片缩略图进入预览模式
- **复制链接**: 点击"复制链接"按钮获取图片 URL
- **删除图片**: 点击"删除"按钮移除不需要的图片
- **搜索排序**: 支持按文件名搜索，多种排序方式
- **批量操作**: 管理员可以批量选择和删除图片

### 后台管理

1. **登录管理**: 访问 `/login` 页面，使用管理员账号登录
2. **统计信息**: 查看总图片数、存储空间、服务状态
3. **图片管理**: 网格/列表视图切换，搜索、排序、批量删除
4. **系统管理**: 数据导出、系统信息查看、一键清空

### 支持的格式

- JPEG / JPG
- PNG
- GIF
- WebP
- BMP

### 文件限制

- **Telegraph**: 单个文件最大 20MB (Telegram 限制)
- **R2**: 单个文件最大 5GB (R2 限制)
- 支持批量上传
- 自动生成缩略图

## ⚙️ API 接口

### 获取可用存储服务

```http
GET /api/storage/available

响应:
{
  "success": true,
  "data": {
    "storages": ["telegraph", "r2"],
    "default": "telegraph"
  }
}
```

### 上传图片

```http
POST /api/upload
Content-Type: multipart/form-data

参数:
- image: 图片文件
- storageType: 存储类型 (telegraph/r2，可选，默认 telegraph)

响应:
{
  "success": true,
  "message": "图片上传成功",
  "data": {
    "filename": "1234567890_123456789.jpg",
    "originalName": "photo.jpg",
    "size": 1024000,
    "url": "http://127.0.0.1:33000/tg/Ab12Cd34.jpg",
    "thumbnailUrl": "http://127.0.0.1:33000/tg/Ab12Cd34.jpg",
    "storageType": "telegraph",
    "uploadTime": "2024-01-01 12:00:00"
  }
}
```

### 获取图片列表

```http
GET /api/images?storageType=telegraph

参数:
- storageType: 存储类型 (telegraph/r2，可选，默认 telegraph)

响应:
{
  "success": true,
  "data": [
    {
      "filename": "1234567890_123456789.jpg",
      "url": "http://127.0.0.1:33000/tg/Ab12Cd34.jpg",
      "thumbnailUrl": "http://127.0.0.1:33000/tg/Ab12Cd34.jpg",
      "size": 1024000,
      "uploadTime": "2024/01/01 12:00:00",
      "storageType": "telegraph"
    }
  ]
}
```

### 删除图片

```http
DELETE /api/images/:filename?storageType=telegraph

参数:
- storageType: 存储类型 (telegraph/r2，可选，默认 telegraph)

响应:
{
  "success": true,
  "message": "图片删除成功"
}
```

### 访问图片（短链接）

**Telegraph 图片：**
```http
GET /tg/:shortId

示例: http://127.0.0.1:33000/tg/Ab12Cd34.jpg
```

**R2 图片：**
```http
GET /r2/:shortId

示例: http://127.0.0.1:33000/r2/Xy98Zw76.jpg
```

特点：
- ✅ 8位随机短ID，简洁美观
- ✅ 通过服务器代理，不暴露真实存储地址
- ✅ 自动设置缓存头，提升访问速度
- ✅ 支持直接在浏览器访问

## 🔧 配置选项

### 环境变量配置

基础配置（在 `docker-compose.yml` 或 `.env` 中）：

```bash
# 管理员账号配置（必需）
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin123

# 默认存储方式（可选，默认为 telegraph）
DEFAULT_STORAGE=telegraph  # 可选: telegraph, r2

# Telegraph 配置（使用 Telegraph 时需要）
TG_BOT_TOKEN=your_telegram_bot_token
TG_CHAT_ID=@your_channel_name  # 或 -1001234567890

# Cloudflare R2 配置（使用 R2 时需要）
R2_ACCOUNT_ID=your_account_id
R2_ACCESS_KEY_ID=your_access_key_id
R2_SECRET_ACCESS_KEY=your_secret_access_key
R2_BUCKET_NAME=your_bucket_name
R2_PUBLIC_DOMAIN=  # 可选，留空使用服务器代理
```

**重要提示：**
- ✅ 所有图片通过服务器代理访问，不暴露真实存储地址
- ✅ R2 无需配置公共访问，更安全
- ✅ 支持短链接格式，简洁美观

详细配置说明请查看 [存储配置文档](STORAGE_CONFIG.md)

### 自动配置机制

应用启动时会自动配置以下内容，无需手动设置：

1. **端口**: 固定为 `33000`
2. **JWT 密钥**: 启动时自动生成随机密钥（64 字节）
3. **图片 URL**: 根据请求动态生成，自动适配访问地址
4. **NODE_ENV**: 在 Dockerfile 中已设置为 `production`
5. **短链接**: 自动生成8位随机ID

### URL 生成规则

图片使用短链接格式，会根据实际访问地址动态生成：

**Telegraph 存储：**
- 访问 `http://localhost:33000` → 图片 URL 为 `http://localhost:33000/tg/Ab12Cd34.jpg`
- 访问 `http://your-domain.com` → 图片 URL 为 `http://your-domain.com/tg/Ab12Cd34.jpg`

**R2 存储：**
- 访问 `http://localhost:33000` → 图片 URL 为 `http://localhost:33000/r2/Xy98Zw76.jpg`
- 访问 `http://your-domain.com` → 图片 URL 为 `http://your-domain.com/r2/Xy98Zw76.jpg`

✅ 无需手动配置 `APP_URL`，系统会自动识别
✅ 短链接格式简洁美观，不暴露真实存储地址

## 🚀 部署建议

### 🐳 Docker 部署（推荐）

```bash
# 生产环境
docker-compose up -d

# 查看日志
docker-compose logs -f

# 停止服务
docker-compose down

# 更新镜像
docker-compose pull && docker-compose up -d
```

### 💻 传统部署

#### 本地开发

```bash
npm run dev
```

#### 生产环境

```bash
npm start
```

#### 使用 PM2

```bash
npm install -g pm2
pm2 start server.js --name "img-tg-r2"
pm2 startup
pm2 save
```

### 🌐 Nginx 反向代理（可选）

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:33000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 处理大文件上传
    client_max_body_size 50M;
}
```

## 🛡️ 安全注意事项

1. **文件类型检查**: 已限制只能上传图片格式
2. **文件大小限制**: 默认限制 10MB
3. **文件名随机化**: 防止文件名冲突和路径攻击
4. **生产环境**: 建议配置 nginx 反向代理和 HTTPS

## 🤝 贡献指南

1. Fork 本项目
2. 创建新的功能分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'Add some amazing feature'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 开启 Pull Request

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## 🐛 问题反馈

如果遇到任何问题，请在 [Issues](https://github.com/yima8966216/img-tg-r2/issues) 页面提交反馈。

---

❤️ **感谢使用 img-tg-r2 云端图床！**
