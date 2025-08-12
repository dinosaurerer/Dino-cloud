# DinoSpace - 私人云盘部署 

<div align="center">
  <p>
    <a href="README_CN.md">中文</a> | <a href="README.md">English</a>
  </p>
  <img 
    width="80%" 
    height="80%" 
    src="./png/0.png" 
    alt="paste" 
    style="border-radius: 16px; object-fit: cover;"
  />
  <h3>基于 Cloudflare + B2 | Bitiful | R2 | Tebi cloud 的私人网盘和剪切板分享</h3>
</div>


<div align="center">
  <a href="https://cloudflare.com/"><img src="https://img.shields.io/badge/Powered%20by-Cloudflare-F38020?logo=cloudflare" alt="Powered by Cloudflare"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License"></a>
<a href="https://vuejs.org/">
  <img src="https://img.shields.io/badge/framework-Vue.js-42b883.svg" alt="Framework Vue.js">
</a>


</div>

# 个人云盘项目

本项目是一个基于 Cloudflare Workers 的多端个人云盘解决方案，支持多种 S3 兼容存储服务，具有现代化的前端界面和安全的后端认证机制。

---

## 技术栈

### 前端
- 框架：Vue.js 3 + Vite
- 样式：TailwindCSS
- 编辑器：Vditor
- 国际化：Vue-i18n
- 图表展示：Chart.js + Vue-chartjs

### 后端
- 运行时：Cloudflare Workers
- 框架：Hono
- 数据库：Cloudflare D1 (基于 SQLite)
- 存储：多 S3 兼容服务（支持 Cloudflare R2、Backblaze B2、AWS S3 等）
- 认证方式：JWT 令牌 + API 密钥

---

## 功能特色

- 多存储后端支持，灵活选择对象存储服务
- 安全认证，支持 JWT 与 API Key
- 现代响应式界面，支持国际化
- 富文本编辑及图表展示，便于管理和统计


### 界面截图

#### 1. Markdown 编辑器  
![Markdown 编辑器](./png/1.png)

#### 2. 文件上传  
![文件上传](./png/2.png)

#### 3. 挂载浏览  
![挂载浏览](./png/3.png)

---

### 管理面板

#### 4. 仪表盘  
![仪表盘](./png/4.png)

#### 5. 文件管理  
![文件管理](./png/5.png)

#### 6. S3 存储配置  
![S3 存储配置](./png/6.png)

---

## 快速开始

1. 克隆仓库  
   ```bash
   git clone https://github.com/dinosaurerer/Dino-cloud.git
   ```
2. 具体流程见原始仓库：[CloudPaste](https://github.com/ling-drag0n/CloudPaste)

## 📄 许可证

Apache License 2.0

本项目使用 Apache License 2.0 许可证 - 详情请参阅 [LICENSE](LICENSE) 文件。


**如果觉得项目不错希望您能给个免费的 star，非常感谢！**
