# Astro + WordPress + Cloudflare Workers：新闻发布自动重建

适用于企业站保留 WordPress 编辑后台、由 Astro 生成静态前台、由 Cloudflare Workers 托管的项目。客户只在 WordPress 后台发布或更新新闻，构建成功后前台自动更新，无需手动部署。

## 先确认边界

- 盘点现有域名、源站、Git 仓库、正式 Worker 和分支，以及 WordPress 的有效插件、内容类型和现有集成。不要把 SEO 插件当作 GEO 自动发布工具。
- 首页、服务页等静态页面仍由 Astro 代码维护。只有明确接入的内容才从 WordPress 同步；没有产品目录或 GEO 就不新加。已有 GEO 或产品目录也要独立验收，不默认允许机器写入直接上线。
- 保留已有公开 URL、后台登录、媒体和业务接口。不要为启用构建改 DNS、登录权限、索引策略或复用其他网站的密钥。

## 部署步骤

1. **先跑通独立预览。** 使用独立预览 Worker、分支、内容源和 Deploy Hook，不绑定正式域名。用测试新闻验证发布、修改和转回草稿：正文、列表、站内搜索和 sitemap 同步增删。验证签名错误或接口异常时构建失败、上一个可用版本仍在线。测试结束后清掉临时源与测试密钥；预览 Worker 名称不要带进正式分支。
2. **让 WordPress 生成已审核内容快照。** 按项目范围部署站点专用插件，限制到允许在后台发布的编辑入口。只纳入允许公开的已发布内容；草稿、自动保存、修订、密码保护文章及未授权的机器写入不能进入快照。对快照做 HMAC 签名；构建端先验签，再校验字段、大小、路径冲突并清洗 HTML。首次启用可初始化一个签名空快照，保留既有静态文章；如需迁入历史内容，逐篇核对，不从公开 REST 接口全量导入。
3. **接入现有正式 Worker。** 在 Workers & Pages → 对应 Worker → Settings → Builds 中，核对已连接的仓库、正式分支、构建命令和部署目标。在 Deploy Hooks 中给正式分支建专用触发器。签名密钥只放在受保护的 WordPress 服务端配置和 Cloudflare 的 **Build variables and secrets**，不是运行时变量；触发 URL 本身是凭证，也只放在受保护配置中。不要写入 Git、公开路径、日志或聊天。相关机制见 [Cloudflare Workers Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/)。
4. **保证定时任务不依赖访客。** WordPress 在短时间内合并多次编辑，并对触发请求失败做有限重试。有条件就在服务器加只跑该站的定时任务，通过本机 HTTPS 调用 WordPress 的 cron，保持证书验证。一次触发被接受只代表进入构建队列，不代表部署成功。
5. **验证正式上线。** 在正式推送前锁定目标 Worker 名、确认上一版可回滚、跑 Astro 构建、链接检查、测试和 Wrangler dry-run。上线后先确认代码部署成功，再通过 WordPress 定时任务触发一次不改内容的正式构建。记录 Build ID，核对 Deployments 里该版本 Ready 且接管流量，再检查公网首页、博客列表、既有文章、站内搜索、sitemap 和后台登录。正式站不发布假文章；没有实发过新文章时，明确记录新内容变动验证是在预览环境完成的。

## 日常操作和故障回滚

- 客户进入 WordPress 后台点击「发布」或「更新」，等几分钟后刷新正式站。保存草稿不会上线；计划发布、第三方导入以及产品同步需单独接入验证。
- 若前台没更新，依次查文章是否符合快照规则、WP-Cron 是否执行、Cloudflare 是否收到触发、构建是否通过、正确版本是否接管流量。已接收但构建失败时，先看构建日志，勿连续重发。重点检查源站证书、签名密钥是否一致、构建变量以及快照格式。
- 已上线版本异常时，先停 WordPress 的发布触发，避免再把问题版本部署回来；在 Cloudflare 回滚到上一个已验证的 Worker 版本，再修复代码或配置。若要永久退出此流程，核对服务器上的该站专用定时任务及插件，按需撤销 Deploy Hook 与构建机密，保留文章和可用备份，不删除内容、不重置账号、不改 DNS。恢复时先走预览并重新验证。
- 如果旧文章仍是仓库里的静态副本，WordPress 撤下不会自动删除那份副本。需要另行从代码移除并检查旧 URL、列表、搜索和 sitemap；不要把这一限制当作通用行为。

## LN7 实例（2026-12-10）

- 正式前台：`www.ln7dropshipping.com`；WordPress：`wordpress.ln7dropshipping.com`；仓库：[wuyoustudio/guiyuan-cf](https://github.com/wuyoustudio/guiyuan-cf)；正式 Worker：`guiyuan-cf`，分支 `main`；独立预览 Worker：`guiyuan-cf-staging`。
- 代码入口：[`wordpress/ln7-approved-news.php`](https://github.com/wuyoustudio/guiyuan-cf/blob/82d36ed0c2ee7ff48664bf3f27bcb35a53f4cf8b/wordpress/ln7-approved-news.php) 和 `src/lib/release-feed.mjs`。WordPress 使用 `LN7_NEWS_RELEASE_KEY`、`LN7_NEWS_BUILD_HOOK`；Cloudflare 构建使用 `LN7_RELEASE_FEED=1`、`LN7_RELEASE_ORIGIN`、`LN7_RELEASE_KEY`。正式环境验证 MySQL/MariaDB 快照锁，并使用每分钟检查一次的站点专用 cron。
- [正式验证构建](https://dash.cloudflare.com/e464d6f7139fa4b5926376a7f32cc302/workers/services/view/guiyuan-cf/production/builds/1412181c-6167-4de9-8102-2e7926d109af) 成功接管 100% 流量。不改文章的验证从排定任务到上线约 **2 分 50 秒**，实际构建及部署不到 1 分钟。可对客户说「大约 3 分钟」，不是 SLA，队列繁忙会更久。没有新增 GEO 或产品集成。
