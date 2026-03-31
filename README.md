# 嵬·教练花名册

> 专业越野跑教练平台 | Professional Trail Running Coaching Platform

## 🎯 项目简介

嵬·教练花名册是一个现代化的越野跑教练展示与管理平台，集成了：

- ✨ **前台展示页** - 精美的教练卡片展示、分级系统、实时咨询
- 🎛️ **后台管理页** - 完整的教练信息管理、数据导入导出
- 💾 **云端数据** - 基于 GitHub 的数据存储，支持跨设备同步
- 📱 **响应式设计** - 完美适配桌面、平板、手机

## 🚀 快速开始

### 前台访问
打开浏览器访问：
```
https://ergou-888.github.io/wei-coach-rostor/
```

### 后台管理
在同一浏览器打开：
```
https://ergou-888.github.io/wei-coach-rostor/manage.html
```

## 📋 功能特性

### 前台（index.html）
- 🎨 极光渐变背景 + 浮动粒子效果
- 💎 三级教练分类（钻石/铂金/黄金）
- 🏷️ 教练标签、战绩、擅长点展示
- 📞 微信咨询快速入口
- 📊 信任徽章（学员数、好评率、冠军数）
- 📱 完全响应式设计

### 后台（manage.html）
- ⚙️ 全局设置（微信二维码配置）
- 👥 教练管理（增删改查）
- 📸 照片上传（支持 URL 和本地上传）
- 🏷️ 动态标签管理
- 💾 数据导入导出（JSON 格式）
- 🔄 实时预览

## 📊 数据结构

所有数据存储在 `data.json`：

```json
{
  "qrCode": "微信二维码URL",
  "coaches": [
    {
      "id": "c1",
      "name": "教练名字",
      "tier": "diamond|platinum|gold",
      "photo": "照片URL",
      "achievements": "战绩",
      "specialties": "擅长点",
      "price": "价格",
      "tags": ["标签1", "标签2"],
      "mbti": "MBTI类型",
      "motto": "一句话宣言"
    }
  ]
}
```

## 🔧 本地开发

### 方式 1：直接打开 HTML
```bash
# Windows
start index.html
start manage.html

# Mac
open index.html
open manage.html

# Linux
xdg-open index.html
xdg-open manage.html
```

### 方式 2：本地服务器（推荐）
```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server

# 然后访问 http://localhost:8000
```

## 📝 更新数据

### 方法 1：后台管理页面
1. 打开 `manage.html`
2. 修改教练信息
3. 点击「保存」
4. 数据自动保存到浏览器 localStorage

### 方法 2：编辑 data.json
1. 直接编辑 `data.json` 文件
2. 提交到 GitHub
3. 前台自动读取最新数据

### 方法 3：导入导出
1. 在后台页面点击「导出 JSON」下载数据
2. 修改后点击「导入 JSON」上传
3. 点击「保存」

## 🌐 部署到 GitHub Pages

### 已完成的步骤
✅ 仓库已创建：`wei-coach-rostor`
✅ 文件已上传
✅ GitHub Pages 已启用

### 访问你的网站
```
https://ergou-888.github.io/wei-coach-rostor/
```

## 🔐 隐私与安全

- 📍 所有数据存储在浏览器本地（localStorage）
- 🔒 不收集用户个人信息
- 📤 支持数据导出备份
- 🌐 GitHub Pages 提供免费 HTTPS

## 📱 浏览器兼容性

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ 移动浏览器（iOS Safari, Chrome Mobile）

## 🎨 自定义

### 修改颜色主题
编辑 HTML 文件中的 CSS 变量：
```css
:root {
  --cyan: #00e5ff;
  --magenta: #ff2d95;
  --gold: #ffc800;
  --purple: #9d4edd;
}
```

### 修改教练数据
编辑 `data.json` 或使用后台管理页面

### 修改微信二维码
在后台页面「全局设置」中上传新的二维码

## 📞 联系方式

- 📧 Email: your-email@example.com
- 💬 WeChat: [微信号]
- 🌐 Website: https://ergou-888.github.io/wei-coach-rostor/

## 📄 许可证

MIT License - 自由使用和修改

---

**最后更新**: 2026-03-31
**维护者**: ergou-888
