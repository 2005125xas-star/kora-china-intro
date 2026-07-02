# KORA 静态网页

这是一个可部署到 GitHub Pages 的纯静态网页项目，用中文介绍 KORA 是什么、怎么使用。

KORA 是一个运行在 Telegram 上的中国本地生活 AI Bot，入口为 [@Kora_china_bot](https://t.me/Kora_china_bot)。页面面向中文用户，说明它如何帮助在中国旅行、生活或短住的用户处理餐饮、咖啡酒吧、City Walk、支付出行和常见生活问题。

## 本地如何打开

直接双击 `index.html` 即可在浏览器打开。

也可以在项目目录里启动一个简单的本地服务：

```bash
python3 -m http.server 8000
```

然后访问：

```text
http://localhost:8000
```

## 如何部署到 GitHub Pages

1. 将本项目推送到 GitHub 仓库。
2. 进入仓库的 `Settings`。
3. 打开 `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. 选择要部署的分支，例如 `main`，目录选择 `/root`。
6. 保存后等待 GitHub Pages 构建完成。

部署完成后，GitHub 会给出可访问的 Pages 地址。

## 文件结构

```text
.
├── index.html
├── styles.css
└── README.md
```

## 说明

- 项目不依赖 React、Next.js、Vite、Tailwind 或其他复杂框架。
- 页面不使用外部 CDN，GitHub Pages 可直接打开。
- CTA 按钮链接到 `https://t.me/Kora_china_bot`。
