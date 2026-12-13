# GitHub Search Mirror

从一批开源项目里选一个来部署，可以先按语言、许可和更新时间缩小范围，再读 README、看维护情况，把候选仓库放进同一个收藏夹。GitHub Search Mirror 把这几步放进一个可自托管的搜索站。

**它不是完整的 GitHub 离线副本。** 获取上游数据仍需要网络。要生成加速的 clone 或 raw 地址，还需自行配置镜像服务。

[Compose 配置](docker-compose.yml) · [环境变量](.env.example) · [开发脚本](package.json) · [反馈问题](https://github.com/Panda-995/github-search-mirror/issues)

## 用 Docker Compose 部署

准备好 Git、Docker 和 Compose v2。在终端执行：

```bash
git clone https://github.com/Panda-995/github-search-mirror.git
cd github-search-mirror
if [ ! -e .env ]; then cp .env.example .env; fi
```

编辑 `.env`，将下面四项换成**各不相同的随机值**。可分别运行 `openssl rand -hex 32` 生成，使用十六进制也能避免数据库连接串中的特殊字符转义问题。

| 必填项 | 用途 |
| --- | --- |
| `POSTGRES_PASSWORD` | PostgreSQL 数据库密码 |
| `AUTH_SECRET` | 登录会话密钥 |
| `MEILISEARCH_API_KEY` | 搜索服务主密钥 |
| `REDIS_PASSWORD` | Redis 密码 |

通过 NAS 局域网地址或域名访问时，把 `NEXTAUTH_URL` 改为浏览器实际使用的完整地址，包含协议和非标准端口。不要提交 `.env`。

```bash
docker compose up -d --build
docker compose ps
```

打开 [localhost:3000](http://localhost:3000)，也可以访问 [健康检查](http://localhost:3000/api/health)。打不开时先执行 `docker compose logs --tail=100 app postgres meilisearch redis`，确认依赖服务是否已就绪。

Compose 启动 Next.js、PostgreSQL 16、Meilisearch 1.8 和 Redis 7。首次创建空数据库卷时，PostgreSQL 会执行 [初始化脚本](scripts/init.sql)。已有数据卷不会因重启而重跑脚本，升级前请先备份数据库。

## 从搜索到选型

1. 搜索项目关键词，用语言、Stars、更新时间、许可证等条件筛选。趋势榜上的新增星标是估算值。
2. 打开详情页，阅读 README、核对上游仓库。健康评分可以帮助筛选，但不能替代安全审查。
3. 登录后创建收藏夹，按用途保存候选项目。搜索历史可用于下次复查。
4. 需要跨语言阅读时，可配置 AI 做摘要、翻译、问答或选型建议。调用时，相关内容会发给所选模型服务商。

## 按需配置

- `GITHUB_TOKEN`：用于 GitHub API 请求。排查限流时可检查令牌状态，读取公开仓库时不要授予不必要的写入权限。
- `MIRROR_BASE_URL`：已有镜像服务的基础地址。未配置时先使用 GitHub 原始地址。
- `ADMIN_EMAILS`：指定管理后台账号邮箱。
- AI 可选 Claude、OpenAI、Gemini、DeepSeek 或自定义 OpenAI 兼容接口。可在个人设置里测试连通性；服务端变量名见 [Compose 文件](docker-compose.yml)。

## 本地开发

推荐 Node.js 22 LTS 和 npm。项目基于 Next.js 16、React 19、TypeScript 和 Drizzle ORM。轻量开发可用 SQLite，在仓库根目录的 `.env.local` 中设置：

```dotenv
DATABASE_PROVIDER=sqlite
SQLITE_DATABASE_PATH=./data/github-search-mirror.sqlite
AUTH_SECRET=请替换为独立随机值
NEXTAUTH_URL=http://localhost:3000
```

```bash
npm ci
npm run dev
```

SQLite 只替代数据库。调试搜索索引和 Redis 缓存时，需另行启动对应服务并设置连接参数。切回 PostgreSQL 时，向运行 Drizzle 的终端提供 `DATABASE_URL`；[Drizzle 配置](drizzle.config.ts) 指向 PostgreSQL，不要对 SQLite 运行 `npm run db:push`。

提交前可执行 `npm run typecheck`、`npm run lint`、`npm test` 和 `npm run build`。

[历史版本说明](https://github.com/Panda-995/github-search-mirror/blob/f60c506c5b996e79a66cea87550cf550c36498aa/README.md#更新日志)

## 许可证

[AGPL-3.0](LICENSE)
