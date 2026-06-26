# 个人开发者主页

一个适合云主机快速上线的静态个人主页，用于记录学习、展示专项能力 Demo，并作为后续博客/API/工具站的入口。

## 当前内容

- `index.html`: 单页个人主页
- `assets/css/styles.css`: 页面样式
- `assets/js/main.js`: 顶部导航滚动状态与年份
- `assets/images/hero-workbench.png`: 首屏视觉图
- `deploy/nginx.conf.example`: Nginx 静态站示例配置

## 本地预览

直接用浏览器打开 `index.html` 即可。也可以在目录中启动一个简单静态服务：

```powershell
python -m http.server 8000
```

然后访问 `http://localhost:8000`。

## 云主机部署建议

1. 安装 Nginx。
2. 把本项目文件上传到 `/var/www/personal-homepage`。
3. 参考 `deploy/nginx.conf.example` 创建站点配置。
4. 把 `server_name` 改成你的域名。
5. 使用 Certbot 或云厂商证书服务配置 HTTPS。

常见命令示例：

```bash
sudo mkdir -p /var/www/personal-homepage
sudo rsync -av --delete ./ /var/www/personal-homepage/
sudo nginx -t
sudo systemctl reload nginx
```

## 下一步可以扩展

- 把学习记录拆成 Markdown 文件并自动生成列表。
- 给每个专项能力 Demo 增加独立页面。
- 使用 Docker 部署后端 API。
- 增加访问日志、健康检查和基础监控。
- 接入 GitHub Actions 或云主机脚本，实现一键发布。
