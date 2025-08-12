
# DinoSpace - Personal Cloud Storage Deployment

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
  <h3>Personal Cloud Storage and Clipboard Sharing Based on Cloudflare + B2 | Bitiful | R2 | Tebi cloud</h3>
</div>

<div align="center">
  <a href="https://cloudflare.com/"><img src="https://img.shields.io/badge/Powered%20by-Cloudflare-F38020?logo=cloudflare" alt="Powered by Cloudflare"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License"></a>
  <a href="https://vuejs.org/">
    <img src="https://img.shields.io/badge/framework-Vue.js-42b883.svg" alt="Framework Vue.js">
  </a>
</div>

# Personal Cloud Storage Project

This project is a multi-platform personal cloud storage solution based on Cloudflare Workers, supporting multiple S3-compatible storage services, featuring a modern frontend interface and secure backend authentication.

---

## Tech Stack

### Frontend
- Framework: Vue.js 3 + Vite
- Styling: TailwindCSS
- Editor: Vditor
- Internationalization: Vue-i18n
- Charting: Chart.js + Vue-chartjs

### Backend
- Runtime: Cloudflare Workers
- Framework: Hono
- Database: Cloudflare D1 (SQLite-based)
- Storage: Multiple S3-compatible services (supports Cloudflare R2, Backblaze B2, AWS S3, etc.)
- Authentication: JWT tokens + API keys

---

## Features

- Support for multiple storage backends, flexible choice of object storage services
- Secure authentication supporting JWT and API Key
- Modern responsive interface with internationalization support
- Rich text editing and chart visualization for easy management and statistics

---

### UI Screenshots

#### 1. Markdown Editor  
![Markdown Editor](./png/1.png)

#### 2. File Upload  
![File Upload](./png/2.png)

#### 3. Mounted Browsing  
![Mounted Browsing](./png/3.png)

---

### Admin Panel

#### 4. Dashboard  
![Dashboard](./png/4.png)

#### 5. File Management  
![File Management](./png/5.png)

#### 6. S3 Storage Configuration  
![S3 Storage Configuration](./png/6.png)

---


## Quick Start

1. Clone the repository  
   ```bash
   git clone https://github.com/dinosaurerer/Dino-cloud.git
   ```

2. For detailed setup and usage instructions, please refer to the original repository: [CloudPaste](https://github.com/ling-drag0n/CloudPaste)

## 📄 License

Apache License 2.0

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---

⭐ If you find this project helpful, please consider giving it a star. Thank you!




