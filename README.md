# 主题和论文追踪（GitHub Actions 版）

每天**工作日 08:00（北京时间）**自动运行：遍历 arXiv 的 cs.AI / cs.CL / cs.LG / cs.CV / cs.RO 五个分类中与 LLM、Agent、生成式 AI、具身智能相关的新论文（不设数量上限），把全部作者及其本人机构、工业界/学术界判定、中文要点等写入一个持续累积的自包含 HTML，并生成当日 Markdown 简报。

- 不需要你自己的电脑开机，不需要租服务器；由 GitHub Actions 的免费 runner 执行。
- 状态保存在仓库文件里：`主题和论文追踪/主题和论文追踪.html`（每次增量更新，按 arXiv ID 去重，保留全部历史）。
- 每次运行的简报保存为 `主题和论文追踪/日报/YYYY-MM-DD.md`。

## 仓库里有什么

```
.github/workflows/paper-tracker.yml   # 定时工作流：周一至周五 00:00 UTC（= 北京 08:00）
主题和论文追踪/任务指令.md              # 交给 DSH agent 的任务说明（不要改路径）
主题和论文追踪/主题和论文追踪.html       # 首次运行后生成；之后持续更新
主题和论文追踪/日报/YYYY-MM-DD.md       # 每次运行后生成
```

工作流做的事：安装 Node 24.22.3 → `npm install -g @deepseek-ai/dsh@0.3.0-rc.2` → 用 headless 模式运行 DSH agent（模型 deepseek-flash，API Key 来自仓库 Secret `DEEPSEEK_API_KEY`）→ 提交更新后的文件回仓库 → 上传运行日志 artifact 供排查。

## 开始前你需要准备

1. **GitHub 账号**。
2. **DeepSeek API Key**：到 <https://platform.deepseek.com/> 创建并充值。GitHub Actions 用 API Key 计费（不能直接用桌面端的账号登录）。**不要把这个 Key 发到聊天里或写进文件**，只放进 GitHub 仓库的 Secret。

## 一次性设置（约 5 分钟）

### 1. 把本目录推送成一个 GitHub 仓库

**方式 A：用 gh CLI（推荐，一条命令建仓库）**

```powershell
cd "C:\Users\Lenovo\Documents\deepseek-harness\default-workspace\主题和论文追踪-github"
gh auth login
git init -b main
git add .
git commit -m "init topic paper tracker"
gh repo create topic-paper-tracker --public --source=. --remote=origin --push
```

**方式 B：在网页上操作**

在 GitHub 新建一个空仓库（建议 **Public**，原因见下方“免费额度”），然后把本目录里的全部文件上传或推送到该仓库的 `main` 分支。务必确认 `.github/workflows/paper-tracker.yml` 也在仓库里。

### 2. 添加 API Key 到仓库 Secret

仓库页面 → **Settings → Secrets and variables → Actions → New repository secret**：

- Name：`DEEPSEEK_API_KEY`
- Secret：粘贴你的 DeepSeek API Key

或者用命令行（会交互式提示你粘贴）：`gh secret set DEEPSEEK_API_KEY`

### 3. 启用并手动测试一次

仓库页面 → **Actions** → 若提示启用 workflows 则启用 → 选择 **主题和论文追踪** → **Run workflow**（手动触发）。第一次运行可能需要几十分钟，在日志里能看到进度。

跑完后检查：

- `主题和论文追踪/主题和论文追踪.html` 已生成/更新；
- `主题和论文追踪/日报/` 下出现当天的 md 文件；
- 日志有报错时，在本次运行页面的 **Artifacts** 下载 `dsh-run-<run_id>-<attempt>`（包含 `dsh-run.out` 和 `dsh-run.err`）排查。

### 4. 之后自动执行

工作流的 cron 是 `0 0 * * 1-5`（UTC），即**北京时间周一至周五 08:00**。注意：

- GitHub 定时任务可能延迟几分钟到更久（高负载时），属于正常现象。
- 如果某天没跑或失败，下次运行会按任务指令里的“补跑规则”，从累计文件里已覆盖的最晚批次起补齐遗漏的工作日批次。
- 定时工作流只在默认分支 `main` 上生效；改完 workflow 记得提交到 main。

## 查看结果

- **下载后看**：在仓库里打开 `主题和论文追踪/主题和论文追踪.html`，点 Raw/下载，用浏览器打开。
- **在线看（可选）**：仓库 **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main，目录选 `/(root)` → Save**。之后访问：
  `https://<你的用户名>.github.io/topic-paper-tracker/主题和论文追踪/主题和论文追踪.html`

## 费用与免费额度

- **GitHub Actions**：公开仓库（Public）使用标准 runner 免费、不限分钟；私有仓库每月有 2,000 分钟免费额度。本任务一次运行可能持续几十分钟到几小时，22 个工作日下来私有仓库的免费额度可能不够，**建议公开仓库**（内容都是公开论文数据和公开作者信息，API Key 只存在 Secret 里，不会暴露）。
- **DeepSeek API**：按 token 计费；工作日 08:00 是空闲时段。按之前估算典型一轮约 ¥2–5，实际以 DeepSeek 账单为准（全量处理几百篇论文 + agent 循环，成本有波动）。
- 想停掉：在 Actions 里禁用 workflow，或删除仓库即可。

## 调整

- **改时间**：编辑 `.github/workflows/paper-tracker.yml` 里的 `cron`。cron 用 UTC；例如北京时间 09:00 = `0 1 * * *`（注意 9:00 起是 DeepSeek 高峰价）。周末也跑就把 `1-5` 改成 `*`。
- **改关注主题/格式**：编辑 `主题和论文追踪/任务指令.md`（每次运行都会读取它）。不要改文件路径 `主题和论文追踪/主题和论文追踪.html`。
- **暂停本机 Windows 上的同名定时任务**，避免两地重复跑、重复计费。

## 说明

- 该工作流依赖 DeepSeek Harness 的 headless 模式：`dsh --profile headless --permission-mode danger-full-access`；模型路由默认 `deepseek-official` / `deepseek-flash`（DSH 0.3.0-rc.2）。
- 工作流使用 `GITHUB_TOKEN`（`permissions: contents: write`）提交文件，不需要额外的 GitHub token。
- 若 DSH 运行报错，工作流仍会把已生成的产物提交上来，然后以失败状态结束并在日志里给出退出码；方便排查后重跑。
