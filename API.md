# API 文档

Base URL: `https://txt.qingyi01.org`

本服务默认不对外公开。未提供有效 API Key 时，页面、静态资源和接口都不可读取。`API_KEY` 未设置或为空时同样拒绝访问，不会回退为公开模式。

## 鉴权

每个请求都必须带上 API Key。支持以下任一方式：

| 方式 | 示例 |
|---|---|
| Query | `?api_key=<API_KEY>` 或 `?api-key=<API_KEY>` |
| Header | `X-API-Key: <API_KEY>` |
| Header | `Authorization: Bearer <API_KEY>` |
| Cookie | 在 `/` 提交 API Key 后，由服务端写入 HttpOnly Cookie `api_key` |

比较 API Key 时使用恒定时间比较。请勿把真实密钥提交进仓库。

浏览器访问建议先打开首页输入 API Key。登录成功后会跳转到 `/download`，后续同站请求使用 Cookie，不必把密钥放进 URL。

未携带密钥时：

- `GET /` 以及浏览器打开的页面只返回 API Key 输入页，不包含小说内容、接口列表、阅读器、榜单或书源状态。
- 其他路径返回 `401`，JSON 客户端收到：

```json
{"code":401,"message":"api key required"}
```

密钥错误时返回 `401`。

`POST /login` 接收表单字段 `api_key`。成功后设置 Cookie 并重定向到 `/download`。`GET /logout` 清除 Cookie。

## 对外接口

对外只提供小说下载接口。

### `GET /api/download`

| 参数 | 必填 | 说明 |
|---|---|---|
| `api_key` | 是 | 也可改用上文其他鉴权方式 |
| `url` | 是 | 小说页面链接。支持番茄、七猫、刺猬猫。也接受别名 `book_url` |
| `start` | 否 | 起始章节，从 1 开始。省略或留空默认为 1 |
| `end` | 否 | 结束章节，从 1 开始，含本章。省略或留空表示下载到最后一章 |

成功响应：

- HTTP 200
- `Content-Type: text/plain; charset=utf-8`
- `Content-Disposition: attachment`，文件名来自书名
- 正文为小说文本，包含章节标题
- 只返回 `start` 到 `end`（含两端）的章节

示例：

```bash
# 下载全书
curl -L "https://txt.qingyi01.org/api/download?api_key=$API_KEY&url=https://fanqienovel.com/page/7615694942362422297" -o book.txt

# 从第 10 章下载到末章
curl -L -H "X-API-Key: $API_KEY" \
  "https://txt.qingyi01.org/api/download?url=https://m.qimao.com/shuku/222767/&start=10" \
  -o book.txt

# 只下载第 10 章到第 20 章（含两端）
curl -L -H "X-API-Key: $API_KEY" \
  "https://txt.qingyi01.org/api/download?url=https://m.qimao.com/shuku/222767/&start=10&end=20" \
  -o book.txt
```

错误响应为 JSON：

| HTTP | 含义 |
|---|---|
| 401 | 缺少或错误的 API Key |
| 400 | 缺少或无效的 `url`；`start` 或 `end` 不是从 1 开始的整数；或 `end` 小于 `start` |
| 404 | 找不到书籍或目录为空 |
| 416 | `start` 或 `end` 超过最后一章，响应中带 `total` |
| 502 | 上游抓取失败，或本次请求未能完成所请求的全部章节 |

下载会复用现有书源识别和章节抓取，并且只允许已知书源域名。服务端会按批抓取所请求的完整区间；超过单次调用适合直接抓取的长度时，会改用 Durable Object 队列在服务端组装。如果仍无法完成全部章节，接口返回明确错误，不会静默截断后当作成功文件返回。超长书籍可能需要较长时间，请让客户端保持连接。

## 页面

以下页面都需要 API Key：

| 路径 | 说明 |
|---|---|
| `/` | 未登录时为 API Key 输入页；登录后跳转到 `/download` |
| `/download` | 粘贴小说链接、可选起始/结束章节并下载 TXT |
| `/read` | 原有在线阅读页，含榜单 |
| `/docs` | 简要接口说明 |
| `/logout` | 清除登录 Cookie |

阅读页调用的搜索、详情、目录、正文、榜单等内部接口同样需要 API Key。这些接口不对外部文档开放。

Telegram `/tg/webhook` 与 `/tg/setup` 也必须带 API Key。Telegram 无法发送该密钥，因此这两条路由对外实际不可用。

## 设置 `API_KEY`

在 Worker 目录执行：

```bash
cd workers
wrangler secret put API_KEY
```

按提示输入密钥。不要把密钥写进 `wrangler.toml`、源码或 Git。

本地开发可在 `workers/.dev.vars` 中设置：

```
API_KEY=replace-with-a-long-random-value
FANQIE_ONLINE_READ=1
```

`workers/.dev.vars` 已被 Git 忽略。
