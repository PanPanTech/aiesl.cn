# aiesl.cn — 站点说明（给 Claude / 任何 AI 助手）

## 站点定位
- 攀攀科技（PanPanTech）**国内中文品牌官网**，面向国内 B2B 客户（连锁商超、生鲜、仓储、物业/幕墙清洗等）。
- 主营：电子价签 ESL、3D 双目客流统计、商用清洁机器人、拣货/具身智能机器人、墨水屏显示、高空幕墙清洗机器人（AFR 系列）；AiESL 数据中台与智能硬件制造。
- 目标：**百度**自然搜索（其次 360/搜狗/必应中国、豆包/文心等国内 AI 引用）→ 留资（`contact.html`）。
- **不做 Google**。英文/海外内容归各自站点，不要把英文站整页翻译搬过来：
  - aiesl.com：海外 ESL 数据中台（英文）
  - aieinksmart.com：ESL 竞品评测 / 选型内容（英文）
  - panpantechnology.com：集团英文官网，清洁/幕墙机器人询盘
  - 本站内容要写成**中文原创、面向国内采购场景**（国内价格口径、国内案例、发票/售后/本地服务），可以引用英文站的产品事实，但不要大段机翻复制。

## 品牌事实（所有页面、llms.txt 必须一致）
- 品牌：攀攀科技 PanPanTech / AiESL
- ICP 备案：**粤ICP备2026035004号-1**（每页页脚必须有，并链接 https://beian.miit.gov.cn/ ）
- 公安联网备案：**尚未在页面展示**——办理后把"粤公网安备 xxxxx号"加到每页页脚（链接 https://beian.mps.gov.cn/ ）
- 不确定的事实（资质、价格、案例、客户名）不要编造，留 TODO 让人工确认

## 百度 SEO 规则
- **内容必须服务端直出**：正文、H1、导航链接要在 HTML 源码里，不要靠 JS 渲染（百度对 JS 渲染支持差）。
- 每页：唯一 `<title>`（≤ 30 个汉字，核心词靠前，品牌放后）、`description`（≤ 78 个汉字）、可加 `keywords`（百度仍会读，3–5 个，别堆砌）；一个 H1；`<meta name="viewport">`；canonical 指向 `https://www.aiesl.cn/...`（首页用 `https://www.aiesl.cn/`，不要用 `/index.html`）。
- 移动端适配：自适应页面，可加 `<meta http-equiv="Cache-Control" content="no-transform">` 防百度转码。
- 图片都要有中文 `alt`；大图压缩（WebP/JPG ≤ 300KB），视频不要放首屏自动加载。
- 结构化数据：Organization / Product / Article / BreadcrumbList 用 JSON-LD；百度对 JSON-LD 支持有限，主要靠清晰 HTML 结构。
- 新页面要同步：`sitemap.xml`（更新 `lastmod`）、`llms.txt`、相关页面内链；上线后在百度搜索资源平台用"普通收录"API 主动推送 URL。
- `robots.txt` 允许 Baiduspider；`baidu_verify_codeva-M5EMDp6ALB.html` 是百度站长验证文件，**不要删**。
- 设计稿 `*.dc.html`、`current-site/` 是过程文件，不应上线；若必须保留在服务器上，需 `noindex` 或在 OpenResty 里返回 404。

## 国内访问 / 性能（硬规则）
- **不要引用境外资源**：Google Fonts、Google Analytics/gtag、Google Tag Manager、reCAPTCHA、YouTube、Cloudflare Turnstile、境外 CDN（unpkg/jsdelivr/cdnjs 在国内不稳定）。字体用自托管 `assets/fonts/`，脚本放本地。
- 统计用**百度统计**（hm.js，代码当前**未安装**，站点 ID 待用户在 tongji.baidu.com 创建后填入）。
- 询盘接口不能依赖 Cloudflare（`inquiry.panpantechnology.com` 国内不稳定），计划用国内云函数 `https://inquiry.aiesl.cn/api/inquiries`（**未部署**）。
- ⚠️ 当前 `assets/main.js` 的 `#leadForm` 是"前端演示"，提交只显示成功提示，**不发送任何数据**。接入真实接口前，不要在页面上宣传"提交后 24 小时内联系"之类承诺。

## 技术与部署
- 纯静态 HTML，无构建步骤。
- **线上 = 阿里云 ECS 121.89.83.63（华北 6 乌兰察布），1Panel + OpenResty 容器 `1Panel-openresty-zXoI`**
  - 站点目录：`/home/centerdata/sites/aiesl.cn/current`（软链接到 `releases/<时间戳>`；容器内 `/www/sites/aiesl.cn/current`）
  - 配置：`/home/centerdata/conf.d/aiesl.cn.conf`（80 → 301 https://www.aiesl.cn；裸域 https 301 到 www）
  - 证书：`/opt/1panel/apps/openresty/openresty/conf/ssl/aiesl.cn/{fullchain,privkey}.pem`
- **push main 不会自动部署到阿里云**：没有 CI、没有 webhook；上线靠人工把文件传到 ECS 新 release 目录再切软链接（2026-09 用过 `deploy_approved.py` 脚本，SSH key 已不在本机）。
- GitHub Pages 也开着（CNAME = www.aiesl.cn），但 DNS 指向阿里云，Pages 只是副本、它的证书申请一直失败（bad_authz）。建议关闭 Pages，避免混淆。
- 部署时**不要上传**：`CLAUDE.md`、`*.dc.html`、`current-site/`、`CNAME`、`.nojekyll`、`.git/`。
- 2026-11-30 证书过期事故：证书是 Let's Encrypt **DNS-01 手动签发**，从未配置自动续期。修复后必须配好自动续期（acme.sh + 阿里云 DNS API，或 1Panel 证书管理 / 阿里云数字证书管理服务），并在到期前 15 天有提醒。

## 工作流
- 新改动开分支 `seo/<主题>-<MMDD>`，合并 main 后**手动部署**，部署后用 `curl -I` 核对 Last-Modified 和页面内容。
- 每月看百度搜索资源平台（ziyuan.baidu.com）：索引量、抓取异常、死链；看百度统计的搜索词。
- 跨站规范见 `E:\桌面\SEO`（总控）。
