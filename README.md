# 🐋 我的 DeepSeek Harness 插件精选

> 收录我在自己机器上**实际安装、逐一 boot 实测通过**的 DeepSeek Harness（DSH）插件合集。
> 每个插件都标明 **出处（GitHub 仓库）**、**用处** 与 **安装方式**，并记录实测中踩过的坑与修复方案。

- **环境**：Windows 11 · `@deepseek-ai/dsh@0.1.0-rc.6` · Node.js 24 · pnpm 11
- **当前生效插件**：**22 个**（16 bundle + 6 手动注册）
- **验证方式**：每个新增插件均在临时端口（3099）起完整实例做 boot 实测，确认「启动干净」后才保留
- **最后验证**：2026-08-14
- **免责声明**：本仓库只做推荐与踩坑记录，各插件版权与许可归原作者；社区插件质量参差，安装前请自查源码与权限

---

## ⚙️ 安装前置

```sh
# 运行 DSH（Web UI，默认 http://127.0.0.1:3080）
npx @deepseek-ai/dsh web

# 安装 bundle 插件（唯一通用命令，替代早先的 repository-plugin / config.yaml 形式）
dsh plugin --profile web add "github:owner/repo"
```

三条铁律（全部来自真实踩坑）：

1. **装完必须重启 `dsh web`**——bundle 层在进程启动时组合，没有热更新；刷新页面没用。
2. **装完做 boot 验证**——静态 `--dump-config` 通过 ≠ 能启动；建议临时端口起实例看日志。
3. **git 插件带构建脚本时**，pnpm 会拦 `allowBuilds`：把报错里给出的**精确键**写进 `~/.dsh/profiles/web/pnpm-workspace.yaml` 再重装（`**` 通配符不被接受，只能用精确 `<name>@<url>`；普通 registry 包用 `包名: true`）。

---

## 📋 插件清单（22 个）

### 一、视觉 · 给纯文本模型装眼睛

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-vision（眼镜）** | [william-jin-cmu/dsh-vision](https://github.com/william-jin-cmu/dsh-vision) | 注册 `view_image` 工具，桥接任意 OpenAI 兼容 VLM 看图；默认智谱免费档 `glm-4.6v-flash`，429 自动降级 `glm-4.1v-thinking-flash`/`glm-4v-flash`。本地路径/URL/data:URL 均可 |
| **dsh-vision-toolkit** | [Anionex/dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) | 视觉工具箱：带意图图片问答、长截图 OCR、前端 UI 还原、grounding、pixel diff、Artifacts |

### 二、上下文 · 记忆

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-memory-evolve** | [csyangwen/dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve) | 五轨长期记忆（用户档案/全局事实/项目关键记忆/项目日志/每日日志）+ 后台自我进化 + 四轨待办 + 技能管理 + 会话广播 + 提示词库。换会话不丢上下文，「越用越懂你」 |
| **dsh-context-doctor** | [Zhenyu98/dsh-context-doctor](https://github.com/Zhenyu98/dsh-context-doctor) | 上下文注入审计：统计 AGENTS.md 指令链/技能目录/工具 schema 的 token 成本，检测重复与冲突，给出裁剪建议（Web 圆环面板 + `context_audit` 工具） |
| **dsh-context** | [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context) | 上下文洞察面板：一眼看清模型上下文窗口的组成与变化——构成对照窗口大小、按请求历史趋势、压缩/注入事件、消息级 token 统计（Chat/Trajectory 旁新增 Context 标签页） |

### 三、输入 · 编辑

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-at-file** | [omdsh-dev/dsh-at-file](https://github.com/omdsh-dev/dsh-at-file) | Codex 风格 `@文件` 引用：输入 `@` 搜索工作区文件并附入 prompt |
| **dsh-paste-input** | [lhh010/dsh-paste-input](https://github.com/lhh010/dsh-paste-input) | Ctrl+V 粘贴文件（带首次告知弹窗）+ 全页拖拽 + 选择文件，发送时复制进工作区临时目录，附件折叠为 chip |
| **dsh-input-history** | [lhh010/dsh-input-history](https://github.com/lhh010/dsh-input-history) | Ctrl+↑/↓ 像终端一样召回/切换已发送消息（刷新页面后仍可用） |
| **dsh-message-edit** | [Moeblack/dsh-message-edit](https://github.com/Moeblack/dsh-message-edit) | 分支式消息编辑、重roll、重试任意历史回合、版本时间线（标题栏 ←/→ 切换分支；Timeline 标签页看完整分支树） |

### 四、回溯 · 后悔药

| 插件 | 出处 | 用处 |
|---|---|---|
| **turn-rewind** | [Anionex/dsh-turn-rewind](https://github.com/Anionex/dsh-turn-rewind) | 对话 + **工作区状态一起回退**（持久 Change Ledger）：每条用户消息下的小图标可预览文件漂移、选择性/全部恢复、并可从该点重启 |

### 五、自动化 · 调度

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-loop** | [vlln/dsh-loop](https://github.com/vlln/dsh-loop) | 定时循环：`/loop` 命令 + `loop` 工具 + 活动状态条 |
| **dsh-automation** | [titanwings/dsh-automation](https://github.com/titanwings/dsh-automation) | 定时任务：Coding 任务按计划在**全新 agent 会话**运行，用户或 agent 均可创建/管理计划 |

### 六、通知 · 提醒 · 音效

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-notification** | [omdsh-dev/dsh-notification](https://github.com/omdsh-dev/dsh-notification) | 回合完成浏览器桌面通知；按结果类型 + 包含/排除关键词规则控制 |
| **dsh-win-notify** | [MuziIsabel/dsh-win-notify](https://github.com/MuziIsabel/dsh-win-notify) | Windows toast 弹窗 + 系统提示音（任务完成/报错/提问/等批准） |
| **dsh-sound-effects-plugin** ⭐修复版 | [JasonJin2006/dsh-sound-effects-plugin](https://github.com/JasonJin2006/dsh-sound-effects-plugin) | Reasonix 风格音效：工作时五声音阶环境乐、完成时 **E6-G6-C7 成功和弦**、需注意时 A6-E6 提示音（Web Audio，零素材）。**原版有宿主加载 bug，本仓库记录修复**（见下） |

### 七、UI · 体验 · 鲸鱼娘

| 插件 | 出处 | 用处 |
|---|---|---|
| **whale-girl** | [vlln/whale-girl](https://github.com/vlln/whale-girl) | 🐋 鲸鱼娘桌宠（QQ 宠物形态）：右下角悬浮、可拖拽/投喂/玩耍，积累资历等级、称号与记忆 |
| **dsh-ui-whale** | [lhh010/dsh-ui-whale](https://github.com/lhh010/dsh-ui-whale) | 全手绘像素鲸鱼伙伴：标题栏常驻，眨眼/摆尾/喷水/爱心/偷懒睡觉 |
| **dsh-ui-progress** | [lhh010/dsh-ui-progress](https://github.com/lhh010/dsh-ui-progress) | 输入框停靠区常驻会话进度条：todos 真实进度 / 实时 token 生成速率 / 中断橘红态 / 待办提醒 |
| **dsh-web-ui-all** | [zhu1090093659/dsh-web-ui](https://github.com/zhu1090093659/dsh-web-ui)（npm `@linxin666/dsh-web-ui-all`） | 全家桶：任务看板（含 cron 定时执行）/ Git 图谱 / 右侧面板（文件树+多格式预览+SCM）/ 实时 token 统计 / 移动端远程配对 / SSH 面板 / 皮肤中心 |

### 八、工程 · Git · 费用

| 插件 | 出处 | 用处 |
|---|---|---|
| **git-identity** | [LoserFox/dsh-git-identity](https://github.com/LoserFox/dsh-git-identity) | git 提交固定使用环境身份（优先 gh CLI 登录账号 + GitHub noreply 邮箱），`GIT_AUTHOR_*`/`GIT_COMMITTER_*` 注入压过一切 git config |
| **dsh-balance** | [TwotwoPiggy/dsh-balance](https://github.com/TwotwoPiggy/dsh-balance) | 实时 token 跟踪 + **高精度会话费用估算**（含峰/谷动态定价），每轮与总费用一目了然 |

### 九、渠道

| 插件 | 出处 | 用处 |
|---|---|---|
| **dsh-lark-channel** | [Roy-oss1/dsh-lark](https://github.com/Roy-oss1/dsh-lark) | 飞书/Lark IM 机器人渠道：每个聊天驱动一个 agent 会话，流式打字机卡片回复，审批问题变可点卡片；WebSocket 长连接无需公网回调。**未配凭据不炸启动**，配好飞书应用 App ID/Secret 后自动启用 |

---

## 🔧 特殊安装说明（6 个非标准安装）

### 1. dsh-vision（原生挂载：clone + 链接宿主依赖 + file:// 注册）

```sh
# ① 取码
git clone https://github.com/william-jin-cmu/dsh-vision ~/.dsh/plugins/dsh-vision

# ② 链接宿主依赖（npm 布局下 schemastery 是 scoped 包！）
mkdir -p ~/.dsh/plugins/dsh-vision/node_modules/@deepseek-ai
ln -s <dsh安装目录>/node_modules/@deepseek-ai/dsh-tools \
      ~/.dsh/plugins/dsh-vision/node_modules/@deepseek-ai/dsh-tools
ln -s <dsh安装目录>/node_modules/@deepseek-ai/schemastery \
      ~/.dsh/plugins/dsh-vision/node_modules/schemastery

# ③ cordis.patch.yml 注册（Windows 下必须 file:/// 前缀，裸路径会被当协议拒绝）
- insert:
    - id: dsh-vision
      name: 'file:///C:/Users/<你>/.dsh/plugins/dsh-vision/lib/index.js'
      config:
        apiKey: '你的智谱/百炼 key'   # 或写 ~/.dsh/.env 的 VISION_API_KEY
```

### 2. 纯客户端插件（memory-evolve / paste-input / input-history / ui-progress / ui-whale）

这类包只有 `dsh.client` 声明、没有 `dsh.bundle`，`dsh plugin add` 只会装成「普通依赖不激活」。两步：

```sh
dsh plugin --profile web add "github:csyangwen/dsh-memory-evolve"
dsh plugin --profile web add "github:lhh010/dsh-paste-input"
dsh plugin --profile web add "github:lhh010/dsh-input-history"
dsh plugin --profile web add "github:lhh010/dsh-ui-progress#v0.9.1"   # 注意按快照选 tag
dsh plugin --profile web add "github:lhh010/dsh-ui-whale"
```

然后在 `~/.dsh/profiles/web/cordis.patch.yml` 手动 insert（见仓库 `cordis.patch.yml` 示例）。

### 3. dsh-sound-effects-plugin（原版 bug + 修复）

- **原版问题**：`package.json` 的 `main`/`exports["."]` 指向 `client.js`（浏览器代码，含 `window`），宿主（Node）加载直接 `window is not defined` → 整树启动失败。
- **修复**：补一个宿主空壳 `index.js`（`export const name` + 空 `apply()`），把 `main`/`exports["."]` 指向它，浏览器代码保留在 `exports["./client"]`。改完后本地 link 安装：

```sh
dsh plugin --profile web add "link:<本地修复版路径>"
```

### 4. dsh-web-ui-all（宠物冲突禁用）

`dsh-web-ui-all` 自带 `@linxin666/dsh-pet`（另一只鲸鱼娘宠物），与 `whale-girl` 抢 `pet` 服务 → boot 报 `service "pet" has been registered`。保留 whale-girl，在 `cordis.patch.yml` 加：

```yaml
- id: pet
  disabled: true
```

### 5. turn-rewind（补旧名 cordis 依赖）

它 import 旧名 `cordis`，而 rc.6 宿主是 `@deepseek-ai/cordis`：

```sh
dsh plugin --profile web add cordis
```

### 6. dsh-lark（allowBuilds + 凭据）

装的时候把 pnpm 报错给出的精确键加进 `pnpm-workspace.yaml` 的 `allowBuilds`（如 `protobufjs: true`）。飞书应用凭据在 Web 设置页配置；不配只是不启用渠道，不影响启动。

---

## 🧹 曾安装后移除（踩坑记录，供避雷）

| 插件 | 移除原因 |
|---|---|
| `@loserfox/telegram` | 未配置 bot token 时 `apply()` 直接抛错 → **整树启动失败**。装「必需凭据」类渠道插件前先确认凭据，否则先别装 |
| `dsh-inspect` | 依赖 `workflows` 服务，而 web profile 默认禁用 `dsh-workflow` → 永久 pending → 启动失败 |
| `dsh-reloader` | **macOS/Linux 专用**：重启命令用 `lsof`/`ps`/`nohup`/`/opt/homebrew/bin/dsh`，Windows 全部不存在 → 无效。Windows 改用双击 .bat 脚本重启 |
| `dsh-deep-whale`（女仆皮肤） | 功能正常，但整套 UI 主题个人觉得太花 → 移除；桌宠 whale-girl 保留 |
| `DSH-better-sidebar` / `dsh-revive` / `dsh-toolkit` | 未装成：分别为供应链 minimumReleaseAge 策略（包太新，约 24h 后自解）、构建需 DSH 源码树、依赖在镜像 404 |
| `dsh-browser`（桥接半） | Chrome 扩展构建成功（可加载 `~/.dsh/browser-extension`）；桥接插件构建脚本在 Windows 下路径分隔符问题失败（作者脚本 mac/Linux 向） |

---

## 📄 参考配置

- 手动注册插件与禁用条目的完整示例：见本仓库 [`cordis.patch.yml`](./cordis.patch.yml)
- pnpm 构建白名单示例：见本仓库 [`pnpm-workspace.yaml`](./pnpm-workspace.yaml)

---

## 🚀 一键启动 / 重启（Windows 双击脚本）

装完插件不用 Ctrl+C。把下面两个 `.bat` 放桌面双击即用（`node.exe` 与 `bin.js` 路径按本机实际调整）：

**启动DSH.bat** —— 已在运行则只开浏览器；未运行则隐藏窗口启动 + 自动开浏览器：

```bat
@echo off
set "DSH_HOME=D:\.dsh"
netstat -ano | findstr "127.0.0.1:3080" | findstr "LISTENING" >nul 2>&1
if %errorlevel%==0 (
    echo [DSH] Already running, opening browser...
    start "" http://127.0.0.1:3080
    timeout /t 2 >nul
    exit /b
)
echo [DSH] Starting dsh web (hidden window)...
powershell -NoProfile -Command "Start-Process -FilePath 'C:\Program Files\nodejs\node.exe' -ArgumentList 'D:\npm-global\node_modules\@deepseek-ai\dsh\lib\bin.js','web' -WindowStyle Hidden"
timeout /t 6 /nobreak >nul
start "" http://127.0.0.1:3080
```

**重启DSH.bat** —— 杀掉 3080 监听进程 → 隐藏窗口重启 → 自动开浏览器：

```bat
@echo off
set "DSH_HOME=D:\.dsh"
echo [DSH] Stopping current dsh web...
for /f "tokens=5" %%a in ('netstat -ano ^| findstr "127.0.0.1:3080" ^| findstr "LISTENING"') do (
    taskkill /F /PID %%a >nul 2>&1
)
timeout /t 3 /nobreak >nul
echo [DSH] Restarting dsh web (hidden window)...
powershell -NoProfile -Command "Start-Process -FilePath 'C:\Program Files\nodejs\node.exe' -ArgumentList 'D:\npm-global\node_modules\@deepseek-ai\dsh\lib\bin.js','web' -WindowStyle Hidden"
timeout /t 6 /nobreak >nul
start "" http://127.0.0.1:3080
```

> 要点：① `DSH_HOME` 显式设置，保证双击运行（非终端环境）也走正确主目录；② `for /f tokens=5` 取的是 `netstat -ano` 行的第 5 列（PID），已实测验证；③ 重启脚本在「未运行」时等同启动，不会出错；④ `taskkill /F` 立即结束，3 秒等待足够端口释放。

---

## License

本仓库的文档与示例配置以 MIT 协议发布。各插件本身的版权与许可归其原作者，使用前请查看各仓库 LICENSE。

*Not affiliated with DeepSeek. DSH is DeepSeek AI's open-source agent harness.*
