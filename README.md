# suziyue · 星屿

个人空间站点，使用纯 HTML / CSS / 原生 JavaScript，无构建步骤，直接部署在 GitHub Pages。

- 正式域名：<https://szysuziyue.com/>
- 仓库：`suziyue1227/homepages`（`CNAME` 指向 `szysuziyue.com`）
- 旧版个人主页保留在 `/legacy/`：<https://szysuziyue.com/legacy/>

## 页面

| 路径 | 内容 |
| --- | --- |
| `/` | 首页：个人介绍、常用入口、控制台入口 |
| `/login.html` | 登录、注册、找回密码、邮件回调 |
| `/dashboard.html` | 需要登录的控制台：便签、昵称、密码、最近登录记录 |
| `/legacy/` | 旧版终端风格个人主页（原 `home.szysuziyue.com` 内容） |

## 登录系统

登录代码集中在 [`assets/js/auth.js`](assets/js/auth.js)，同一套接口支持两种模式，由 [`assets/js/config.js`](assets/js/config.js) 决定：

### 1. 本地演示模式（当前默认）

- `authMode: "local"`，不需要任何后端或账号。
- 注册时生成随机盐，使用 WebCrypto **PBKDF2-SHA256 / 210,000 次迭代** 计算密码哈希，只保存哈希不保存明文密码。
- 会话有过期时间：勾选“记住我”为 30 天，否则为 12 小时。
- 修改密码会使旧会话版本失效。
- **重要限制**：GitHub Pages 是纯静态托管，所有账号数据和校验逻辑都在浏览器里，用户可以通过开发者工具绕过页面保护。这个模式适合展示和个人使用，不能保护真正敏感的数据，也不能跨设备同步。

### 2. Supabase 云端模式（可选，真实服务端认证）

1. 在 [Supabase](https://supabase.com/dashboard) 创建一个项目。
2. 在 `Authentication → Providers` 中启用 Email。
3. 在 `Authentication → URL Configuration` 中把 Site URL 设为 `https://szysuziyue.com`，并在 Redirect URLs 中加入 `https://szysuziyue.com/login.html` 和本地预览地址 `http://localhost:8000/login.html`。代码会把注册确认和找回密码邮件显式重定向到 `/login.html`。
4. 打开 [`assets/js/config.js`](assets/js/config.js)，改为：

   ```js
   window.SZY_CONFIG = {
     siteName: "星屿",
     authMode: "supabase",
     supabaseUrl: "https://你的项目.supabase.co",
     supabaseAnonKey: "你的 anon public key",
   };
   ```

5. 提交并推送。前端通过 Supabase GoTrue REST API 完成注册、登录、邮件确认、找回密码和修改密码，密码由 Supabase 在服务端验证。

注意：

- 前端只能使用 **anon public key**，绝对不要把 `service_role` key 放进仓库。
- 使用本地模式注册的账号不会迁移到 Supabase，切换模式后需要重新注册。
- 当前仓库没有可用的 Supabase 项目密钥，因此默认保持本地模式；页面和 README 都明确标注了这一点。

## 自定义域名与 DNS

`CNAME` 文件已经写入 `szysuziyue.com`。在阿里云 DNS（域名的 NS 是 `dns29.hichina.com` / `dns30.hichina.com`）添加：

| 记录类型 | 主机记录 | 记录值 |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `suziyue1227.github.io` |

如果希望 IPv6 也生效，可以再为 `@` 添加 GitHub Pages 的四条 AAAA 记录：`2606:50c0:8000::153`、`2606:50c0:8001::153`、`2606:50c0:8002::153`、`2606:50c0:8003::153`。

然后在仓库 `Settings → Pages` 中确认：

- Source：`Deploy from a branch`，分支 `main`，目录 `/ (root)`
- Custom domain：`szysuziyue.com`
- 勾选 `Enforce HTTPS`（证书可能需要等待几分钟到几十分钟）

说明：

- `CNAME` 文件会随 `main` 分支发布，GitHub Pages 以源分支根目录的 `CNAME` 为准。
- 仓库原来通过 `home.szysuziyue.com` 提供旧版主页；切换到根域名后，`home.szysuziyue.com` 的站点绑定会被替换。旧版内容已保留在 `/legacy/`，但旧子域名本身需要另外的仓库或重定向配置才能继续访问。
- 根域名和 `www` 的解析记录必须实际生效后，GitHub Pages 才能签发 HTTPS 证书。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000/
```

必须通过 HTTP 服务访问，不要直接双击 HTML 文件：ES Module 和 WebCrypto 在 `file://` 下可能受限。

## 目录结构

```
.
├── index.html
├── login.html
├── dashboard.html
├── 404.html
├── CNAME
├── .nojekyll
├── assets/
│   ├── css/style.css
│   ├── favicon.svg
│   └── js/
│       ├── config.js       # 登录模式配置
│       ├── auth.js         # local / Supabase 双模式认证
│       ├── site.js         # 星点背景、导航、滚动动画、登录状态 UI
│       ├── login.js        # 登录页交互
│       └── dashboard.js    # 控制台交互
└── legacy/                 # 旧版个人主页
```

## 备注

- 站点无第三方运行时依赖；字体使用系统字体栈，不加载 Google Fonts。
- 便签保存在 `localStorage` 的 `szy.space.note.v1:<userId>` 下，按账号隔离但只限当前浏览器。
- 登录记录只保存在当前浏览器，用于展示最近登录，不是服务端审计日志。
- 所有页面在无 JavaScript 的情况下仍可阅读首页；登录、注册和控制台功能需要 JavaScript。
