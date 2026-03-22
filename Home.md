Welcome to the web_nav wiki!
# 🌐 啃魂导航

一个简洁优雅的静态网址导航网站，支持网址收录提交、主题切换、PWA离线访问等功能。

## ✨ 特性

- 🚀 **纯静态部署** - 无需后端，可部署在任何静态托管平台
- 📱 **响应式设计** - 完美适配桌面端和移动端
- 🎨 **主题切换** - 支持日间/夜间两种主题模式，自动适配系统主题
- 🔍 **多引擎搜索** - 支持百度、Google、必应等搜索引擎
- 📝 **网址提交** - 用户可提交网站，管理员后台审核
- 🔐 **安全保护** - 管理后台密码保护，会话管理
- 📴 **PWA支持** - Service Worker实现离线访问
- 🎯 **SEO优化** - 完整的meta标签、sitemap、robots.txt
- 📊 **访问统计** - 集成百度统计和Google Analytics
- 🌐 **在线翻译** - 支持多语言翻译功能
- 📅 **实时时钟** - 显示当前时间和问候语

## 🎉 最新更新 (2026-03-22)

项目已完成全面改进和优化：

- ✅ 管理后台添加密码保护机制
- ✅ 模块化重构，统一配置管理
- ✅ 移除冗余jQuery版本，减少94KB
- ✅ 完整的SEO优化
- ✅ PWA离线访问支持
- ✅ 访问统计集成
- ✅ 日间/暗间模式完善
- ✅ 侧边栏收起/展开功能
- ✅ 在线翻译插件
- ✅ 版权栏优化

## 📁 项目结构

```
web_nav/
├── index.html          # 主页面
├── admin.html          # 管理后台（密码保护）
├── commit.html         # 网站提交页面
├── 404.html            # 404错误页面
├── config.js           # 统一配置文件 ⭐
├── manifest.json       # PWA应用清单
├── sw.js               # Service Worker
├── sitemap.xml         # 站点地图
├── robots.txt          # 爬虫规则
├── CNAME               # GitHub Pages域名配置
├── about/
│   └── index.html      # 关于页面
├── data/
│   └── sites.json      # 网站数据 ⭐
└── assets/
    ├── css/            # 样式文件
    ├── js/             # JavaScript模块
    │   ├── main.js            # 主应用逻辑 ⭐
    │   ├── analytics.js       # 访问统计 ⭐
    │   ├── nav-data.js        # 导航数据结构
    │   └── nav-loader.js      # 导航加载器
    ├── images/         # 图片资源
    └── fontawesome-5.15.4/  # 图标库
```

### 核心文件说明

#### `config.js` - 统一配置管理
**用途：** 集中管理所有配置项
**包含：**
- 网站基本信息（名称、标题、描述等）
- 主题配置
- 搜索引擎配置
- 数据存储配置
- 管理员配置
- API配置
- 功能开关
- 访问统计配置

#### `data/sites.json` - 网站数据
**用途：** 存储所有导航网站的数据
**结构：**
```json
{
  "categories": [
    {
      "name": "分类名称",
      "icon": "图标",
      "sites": [
        {
          "name": "网站名称",
          "url": "网站地址",
          "description": "描述"
        }
      ]
    }
  ]
}
```

#### `assets/js/main.js` - 主应用逻辑
**功能：**
- 时钟和问候语更新
- 搜索功能
- 主题切换
- 在线翻译
- 侧边栏切换
- 应用初始化

#### `assets/js/analytics.js` - 访问统计
**功能：**
- 百度统计集成
- Google Analytics集成
- 事件跟踪
- 页面浏览跟踪

## 🚀 快速开始

### 本地预览

```bash
# 克隆项目
git clone https://github.com/yolialisproxy/web_nav.git
cd web_nav

# 使用任意HTTP服务器运行
python -m http.server 8000  # Python 3
# 或
npx http-server -p 8000     # Node.js

# 访问 http://localhost:8000
```

### 快速部署

#### 方式一：GitHub Pages（推荐）

```bash
# 1. 创建GitHub仓库并推送代码
git init
git add .
git commit -m "初始化导航网站"
git remote add origin https://github.com/你的用户名/nav.git
git push -u origin main

# 2. 在GitHub仓库设置中启用Pages
# Settings → Pages → Source: main branch → Save

# 3. 访问 https://你的用户名.github.io/nav
```

**优点：**
- ✅ 免费托管
- ✅ 自动HTTPS
- ✅ 自定义域名支持
- ✅ 自动部署

#### 方式二：Vercel（最快）

```bash
# 1. 安装Vercel CLI
npm install -g vercel

# 2. 一键部署
vercel --prod

# 3. 访问生成的URL
```

**优点：**
- ✅ 免费额度充足
- ✅ 全球CDN加速
- ✅ 自动HTTPS
- ✅ 快速部署

#### 方式三：Netlify部署

通过Web界面部署：
1. 访问 [Netlify](https://www.netlify.com/)
2. 点击 `New site from Git`
3. 选择你的Git仓库
4. 配置部署设置：
   - Build command: 留空
   - Publish directory: `/`
5. 点击 `Deploy site`

**优点：**
- ✅ 免费托管
- ✅ 自动HTTPS
- ✅ 表单处理
- ✅ 无服务器函数支持

#### 方式四：Cloudflare Pages部署

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 进入 `Pages` → `Create a project`
3. 选择 `Connect to Git`
4. 选择你的GitHub仓库
5. 配置构建设置：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `/`
6. 点击 `Save and Deploy`

**优点：**
- ✅ 免费无限带宽
- ✅ 全球CDN
- ✅ DDoS防护
- ✅ 快速响应

#### 方式五：Nginx部署（自有服务器）

##### 步骤1：上传文件到服务器
```bash
# 使用SCP上传
scp -r /home/yoli/GitHub/web_nav/* user@your-server:/var/www/nav/

# 或使用rsync
rsync -avz /home/yoli/GitHub/web_nav/ user@your-server:/var/www/nav/
```

##### 步骤2：配置Nginx
创建Nginx配置文件 `/etc/nginx/sites-available/nav.conf`：
```nginx
server {
    listen 80;
    listen 443 ssl http2;
    server_name nav.example.com;

    # SSL证书配置
    ssl_certificate /path/to/ssl/cert.pem;
    ssl_certificate_key /path/to/ssl/key.pem;

    # 网站根目录
    root /var/www/nav;
    index index.html;

    # 启用gzip压缩
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # 缓存静态资源
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Service Worker
    location /sw.js {
        add_header Cache-Control "no-cache";
    }

    # 主页面
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 禁止访问敏感文件
    location ~ /(config\.js|\.vscode|\.codeartsdoer|\.git) {
        deny all;
    }
}
```

##### 步骤3：启用站点
```bash
# 创建软链接
sudo ln -s /etc/nginx/sites-available/nav.conf /etc/nginx/sites-enabled/

# 测试配置
sudo nginx -t

# 重载Nginx
sudo systemctl reload nginx
```

## 🔧 配置说明

### 1. 修改管理密码

编辑 `admin.html` 第26行：
```javascript
const ADMIN_PASSWORD = 'your_secure_password'; // 修改为强密码
```

### 2. 修改网站信息

编辑 `config.js`：
```javascript
site: {
    name: '你的导航名称',
    title: '你的导航标题',
    description: '你的网站描述',
    keywords: '关键词1,关键词2,关键词3',
    author: '你的名字',
    version: '1.0.0'
}
```

### 3. 自定义网站数据

编辑 `data/sites.json` 添加网站分类和链接：
```json
{
  "categories": [
    {
      "name": "分类名称",
      "icon": "🎯",
      "sites": [
        {
          "name": "网站名称",
          "url": "https://example.com",
          "description": "网站描述"
        }
      ]
    }
  ]
}
```

### 4. 启用访问统计

编辑 `config.js`：
```javascript
analytics: {
    baidu: '你的百度统计ID',  // 例如：'1234567890abcdef'
    google: 'G-XXXXXXXXXX'     // Google Analytics ID
},
enableAnalytics: true
```

## 🔒 HTTPS配置

### 使用Let's Encrypt（免费SSL证书）

对于Nginx服务器：
```bash
# 安装Certbot
sudo apt install certbot python3-certbot-nginx

# 获取证书
sudo certbot --nginx -d nav.example.com

# 自动续期
sudo certbot renew --dry-run
```

对于其他部署平台：
- GitHub Pages: 自动提供HTTPS
- Vercel: 自动提供HTTPS
- Netlify: 自动提供HTTPS
- Cloudflare: 自动提供HTTPS

## ✅ 部署后检查

### 功能测试清单
- [ ] 网站可以正常访问
- [ ] 所有页面可以正常加载
- [ ] 网站图标正常显示
- [ ] 搜索功能正常工作
- [ ] 主题切换功能正常
- [ ] 管理后台可以正常登录
- [ ] 网站提交功能正常
- [ ] PWA可以正常安装
- [ ] Service Worker正常注册
- [ ] 在线翻译功能正常
- [ ] 侧边栏切换功能正常

### 性能测试
使用以下工具测试网站性能：
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [WebPageTest](https://www.webpagetest.org/)

### SEO检查
- [ ] 在Google Search Console提交sitemap
- [ ] 检查meta标签是否正确
- [ ] 测试Open Graph标签（Facebook分享预览）
- [ ] 测试Twitter Card标签

### 安全检查
- [ ] 确保HTTPS正常工作
- [ ] 检查敏感文件是否无法访问
- [ ] 验证管理后台密码保护
- [ ] 测试robots.txt是否生效

## 🔧 功能使用

### 管理后台
- 访问 `/admin.html` 进入管理后台
- 默认密码：`admin123`（请修改）
- 可查看、审核、删除提交的网站

### 网站提交
- 访问 `/commit.html` 提交新网站
- 填写网站信息和分类
- 管理员审核后显示在导航中

### 主题切换
- 点击设置面板中的主题切换按钮
- 或使用快捷键 `Ctrl+,` 打开设置
- 支持日间/暗间模式，自动适配系统主题
- 设置自动保存到localStorage

### 侧边栏切换
- 点击左下角的方形按钮切换侧边栏
- 侧边栏收起时，主内容区域自动调整
- 按钮位置随侧边栏状态自动调整

### 在线翻译
- 在左下角的小组件中输入要翻译的文本
- 选择源语言和目标语言
- 点击翻译按钮获取结果
- 支持中文、英语、日语、韩语

### PWA功能
- 支持添加到主屏幕
- 支持离线访问
- 自动缓存静态资源

## 🛠️ 技术栈

- HTML5 + CSS3 + JavaScript
- jQuery 3.2.1
- Bootstrap 4.3.1
- Font Awesome 5.15.4
- Service Worker (PWA)

## 📊 监控与维护

### 1. 访问统计监控
- 定期查看百度统计或Google Analytics
- 关注用户访问路径和行为
- 优化热门页面的加载速度

### 2. 性能监控
- 设置性能告警
- 监控页面加载时间
- 定期优化资源文件

### 4. 内容更新
- 定期更新网站数据（data/sites.json）
- 审核用户提交的网站
- 删除无效或过时的链接

### 4. 安全维护
- 定期更换管理密码
- 检查访问日志
- 更新依赖版本

## 🔧 常见问题解决

### 问题1：PWA无法安装
**原因：** 未使用HTTPS或manifest.json配置错误
**解决：** 
- 确保网站使用HTTPS
- 检查manifest.json格式是否正确
- 检查Service Worker是否正常注册

### 问题2：Service Worker未更新
**原因：** 浏览器缓存了旧的Service Worker
**解决：**
```javascript
// 在浏览器控制台执行
navigator.serviceWorker.getRegistrations().then(function(registrations) {
    registrations.forEach(function(registration) {
        registration.unregister();
    });
});
// 然后刷新页面
```

### 问题3：管理后台无法登录
**原因：** 密码错误或localStorage被禁用
**解决：**
- 检查密码是否正确
- 确保浏览器允许使用localStorage
- 清除浏览器缓存后重试

### 问题4：网站图标不显示
**原因：** 图标路径错误或格式不支持
**解决：**
- 检查图标文件是否存在
- 确保图标路径正确
- 使用推荐的图标格式（SVG、PNG）

### 问题5：在线翻译不工作
**原因：** 翻译API被屏蔽或网络问题
**解决：**
- 检查网络连接
- 确保可以访问翻译API
- 尝试使用VPN

### 问题6：侧边栏切换没反应
**原因：** JavaScript未正确加载或ID不匹配
**解决：**
- 检查浏览器控制台是否有错误
- 确保main.js正确加载
- 检查sidebar和container的ID是否正确

## 📝 开发建议

### 代码规范
- 使用ES6+语法
- 遵循模块化设计
- 添加必要的注释
- 保持代码整洁

### 安全建议
- 定期更换管理密码
- 不要在代码中硬编码敏感信息
- 使用HTTPS部署
- 定期更新依赖版本

### 维护建议
- 定期检查和更新网站数据
- 监控访问统计
- 备份重要数据
- 关注用户反馈

## 📄 许可证

[MIT License](./LICENSE)

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

- GitHub: https://github.com/yolialisproxy
- Email: yoli_alis@2925.com
- 个人论坛: https://kenhun.discourse.group

---

⭐ 如果这个项目对你有帮助，欢迎 Star 支持！
