# mimotion

![刷步数](https://github.com/zhangyangeng/mimotion/actions/workflows/run.yml/badge.svg)
[![GitHub forks](https://img.shields.io/github/forks/zhangyangeng/mimotion?style=flat-square)](https://github.com/zhangyangeng/mimotion/forks)
[![GitHub stars](https://img.shields.io/github/stars/zhangyangeng/mimotion?style=flat-square)](https://github.com/zhangyangeng/mimotion/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/zhangyangeng/mimotion?style=flat-square)](https://github.com/zhangyangeng/mimotion/issues)

## 简介

- 小米运动自动刷步数，同步到微信、支付宝运动排行榜。小米运动 App 现名 `Zepp Life`，下文仍称小米运动，下载注册时请搜索 `Zepp Life`。
- 注册账号后建议先到以下第三方网站测试账号能否正常刷步（这些站点均来自网络，不保证安全与有效性）：
  - https://steps.hubp.de/ 提示密码错误时可以多试几次，或切换网络
  - https://bs.yanwan.store/run4/ 验证码 001 或 998
- 如果刷完步数同步不到支付宝，建议重新注册一个新的小米运动账号。

### 新注册账号必看

新注册账号没绑定过手环，华米会拦截向微信同步步数，需要先绑定一次小米手环（1-7 代任意一款）：

1. 前往 `https://bs.yanwan.store/run4/` 执行一次步数同步
2. 该网站会自动为你的账号绑定一个虚拟设备（感谢该建站大佬）
3. 在 Zepp Life 中可以看到这个虚拟设备
4. 之后按本文配置即可正常同步

## 目录

- [一、配置项总表](#一配置项总表)
- [二、部署步骤](#二部署步骤)
- [三、注意事项](#三注意事项)
- [四、查看执行记录](#四查看执行记录)
- [五、同步本仓库的最新代码](#五同步本仓库的最新代码)
- [六、忘记配置怎么办](#六忘记配置怎么办)
- [七、清理历史提交](#七清理历史提交)
- [八、本地开发](#八本地开发)
- [九、感谢](#九感谢)

## 一、配置项总表

所有配置都放在仓库的 `Settings -> Secrets and variables -> Actions`，分两类：

- **Secret**：加密保存，存进去之后无法再查看，只能删除或覆盖。含密码、令牌、密钥的配置都放这里。
- **Variable**：明文可见，随时能改。只放时段、开关这类不敏感配置。

快捷跳转：[Secrets](../../settings/secrets/actions) ｜ [Variables](../../settings/variables/actions)

### Secrets

| 名称 | 必填 | 作用 |
|---|---|---|
| `PAT` | 必填 | 个人访问令牌，用于检出代码，以及 `Random Cron` 提交 `run.yml` |
| `CONFIG` | 必填 | 账号、步数、推送等全部配置，JSON 格式，字段见[二、部署步骤](#二部署步骤) |
| `AES_KEY` | 推荐 | 16 位密钥，用于加密保存登录 token 和绑定设备 ID，减少重复登录导致的 429 |
| `INSPECT_WECHAT_HOOK_KEY` | 可选 | 「提取配置信息」用，企业微信机器人 key |
| `INSPECT_TELEGRAM_BOT_TOKEN` | 可选 | 「提取配置信息」用，telegram 机器人 token |
| `INSPECT_TELEGRAM_CHAT_ID` | 可选 | 「提取配置信息」用，telegram 聊天 chatId |
| `INSPECT_AES_KEY` | 可选 | 「提取配置信息」用，16 位密钥 |

### Variables

| 名称 | 必填 | 作用 |
|---|---|---|
| `CRON_HOURS` | 可选 | 定时执行的 **UTC** 小时，逗号分隔，如 `15` 代表北京时间 23 点。改完需手动跑一次 `Random Cron` |
| `RANDOM_SLEEP_MAX_MINUTES` | 可选 | 定时任务开始前的最大随机休眠分钟数，不配置默认 60，填 `0` 不休眠 |
| `SCHEDULE_WINDOW_HOURS` | 可选 | 允许定时任务执行的**北京时间**整点，逗号分隔，如 `23` 或 `23,0`。不配置则不限制 |
| `ENABLE_SCHEDULE` | 可选 | 填 `false` 关闭定时执行，只保留手动触发。不配置或填其它值为开启 |

> 时区容易搞混：`CRON_HOURS` 填的是 **UTC**（北京时间 - 8），`SCHEDULE_WINDOW_HOURS` 填的是**北京时间**。

## 二、部署步骤

### 步骤 1：Fork 仓库并创建 PAT

#### 方式一：Fine-grained token（推荐）

- 前往 [https://github.com/settings/tokens?type=beta](https://github.com/settings/tokens?type=beta) 创建，建议用 Fine-grained token，避免令牌泄露后影响其它仓库。
- 填写 token 名称，用于自己区分用途。
- 选择有效期，最长 1 年，到期需续期或重建。
- `Repository access` 选择 `Only select repositories`，勾选自己 fork 后的仓库（搜索 mimotion）。
- 展开 `Repository permissions`，勾选以下四项，其余不勾：
  - `Actions`：`Read and write`
  - `Contents`：`Read and write`，`Random Cron` 需要提交 `run.yml`
  - `Metadata`：`Read-only`，必选
  - `Workflows`：`Read and write`，需要更新 `.github/workflows` 下的文件

#### 方式二：Classic token（不限时，权限更大）

- 不建议使用：这类 token 无法限定单个仓库，一旦泄露可以访问你的所有仓库。
- 前往 [https://github.com/settings/tokens/new](https://github.com/settings/tokens/new) 创建，名称和有效期自选。
- `Select scopes` 勾选 `repo` 和 `workflow` 即可。

#### 生成并保存

- 点击页面底部的 `Generate token` 生成，**立即复制保存**，关闭页面后无法再次查看。

### 步骤 2：填写 Secrets 与 Variables

- 前往 `Settings -> Secrets and variables -> Actions`，点击 `New repository secret` 添加 Secret。
- 必填三个：`PAT`（上一步的令牌）、`CONFIG`（账号配置，见下表）、`AES_KEY`（16 位字符串，不要用中文）。
- 可选变量见[一、配置项总表](#一配置项总表)，只影响定时行为，不配也能正常刷步。

#### 关于 AES_KEY

- 配置后程序会用该密钥加密保存各账号的 token 和绑定设备 ID，减少重复登录。
- 首次配置后运行时可能提示「密钥不正确或者加密内容损坏 放弃token」，**属正常现象**：仓库里原文件是用别的密钥加密的，程序会忽略它并生成一份新的，下次运行就正常了。
- 每个仓库都会保存一份 `encrypted_tokens.data`，更新代码时会被覆盖，**务必先备份**，更新完再放回仓库并提交。

#### 关于 CONFIG

- Secret 是密文，提交后无法查看，只能删除或覆盖，建议本地也存一份；忘记了可以用[六、忘记配置怎么办](#六忘记配置怎么办)导出来。
- 示例：

  ```json
  {
    "USER": "abcxxx@xx.com",
    "PWD": "password",
    "MIN_STEP": "18000",
    "MAX_STEP": "25000",
    "PUSH_PLUS_TOKEN": "",
    "PUSH_PLUS_HOUR": "",
    "PUSH_PLUS_MAX": "30",
    "PUSH_WECHAT_WEBHOOK_KEY": "",
    "TELEGRAM_BOT_TOKEN": "",
    "TELEGRAM_CHAT_ID": "",
    "DINGTALK_WEBHOOK": "",
    "DINGTALK_SECRET": "",
    "SLEEP_GAP": "5",
    "USE_CONCURRENT": "False"
  }
  ```

#### CONFIG 字段说明

| 字段名 | 说明 |
|---|---|
| USER | 小米运动登录账号，仅支持小米运动对应的手机号或邮箱，不支持小米账号 |
| PWD | 小米运动登录密码 |
| MIN_STEP | 最小步数，默认 18000 |
| MAX_STEP | 最大步数，默认 25000。步数范围随北京时间线性增长，22 点达到最大值，详见[注意事项](#三注意事项)第 8 条 |
| PUSH_PLUS_TOKEN | pushplus 的个人 token，申请地址 [pushplus](https://www.pushplus.plus/push1.html)，工作流结束后推送每个账号的执行状态，不需要则留空 |
| PUSH_PLUS_HOUR | 只在某个整点推送 pushplus 消息，值是整数，比如 `23` 表示只在北京时间 23 点执行的那次推送；留空或非数字则每次都推 |
| PUSH_PLUS_MAX | pushplus 最多推送多少个账号的详情，默认 30，超过只推概要，避免内容过长推送失败 |
| PUSH_WECHAT_WEBHOOK_KEY | 企业微信机器人的 key，完整地址为 `https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key={key}`，这里只填 `{key}` |
| TELEGRAM_BOT_TOKEN | telegram 机器人 token，需同时配置 `TELEGRAM_CHAT_ID`，否则不推送 |
| TELEGRAM_CHAT_ID | telegram 的 chatId，需同时配置 `TELEGRAM_BOT_TOKEN` |
| DINGTALK_WEBHOOK | 钉钉群机器人的 webhook 地址 `https://oapi.dingtalk.com/robot/send?access_token=xxx`，也可以只填 access_token |
| DINGTALK_SECRET | 钉钉机器人加签密钥（`SEC` 开头）。安全设置选「加签」时填，程序会自动计算 timestamp 和 sign；未开启加签则留空 |
| SLEEP_GAP | 多账号之间的执行间隔，单位秒，默认 5 |
| USE_CONCURRENT | 是否多线程执行，实验性功能。账号多可以设为 `True`，启用后 `SLEEP_GAP` 失效 |

支持的推送通道：pushplus、企业微信机器人、telegram 机器人、钉钉群机器人，可同时配置多个。

### 步骤 3：多账户设置（可选）

多个账号用 **#** 分隔，分别填到 `USER` 和 `PWD`：

```json
{
  "USER": "13800138000#13800138001",
  "PWD": "abc123qwe#abcqwe2",
  "MIN_STEP": "18000",
  "MAX_STEP": "25000"
}
```

- **#** 分隔的账号和密码数量必须一致，否则跳过执行。
- 账号数量理论无上限，实际受 GitHub Actions 资源和华米接口限制，推送内容也有长度限制，具体上限自行测试。

### 步骤 4：自定义启动时间与执行窗口

#### 方式一：使用 `CRON_HOURS` 变量（推荐）

- 在 Variables 页面添加 `CRON_HOURS`，填写 **UTC** 小时，逗号分隔。例如 `0,2,4,6,8,14` 对应北京时间 `8,10,12,14,16,22`。
- 修改后请到 Actions 手动触发一次 `Random Cron`，它会把新的时间写进 `run.yml`；平时的刷步数不会产生任何提交。
- 想每天北京时间 23 点执行，填 `15` 即可。

#### 方式二：直接修改 `run.yml` 的 cron 表达式

格式为 `分 小时 日期 月份 年份`，GitHub Actions 用 UTC，即北京时间 - 8：

```yaml
on:
  schedule:
    - cron: '0 0,2,4,6,8,14 * * *'
```

- 如果同时配了 `CRON_HOURS`，下次跑 `Random Cron` 时小时段会被变量值覆盖，两种方式**选一个**即可。
- 0 点是 GitHub 的执行高峰，排队可能延后一两小时，建议从 2 点开始排。

#### 可选：`RANDOM_SLEEP_MAX_MINUTES` 随机延迟

- 填最大随机等待分钟数，如 `30` 表示随机休眠 0~30 分钟，填 `0` 不休眠；不配置默认 60。
- 只对定时触发生效，手动 `Run workflow` 会跳过休眠立即执行。
- 作用是把执行时刻打散，避免同一时间大量仓库一起请求华米接口。

#### 可选：限定执行窗口

GitHub 的定时触发是「尽力而为」，高峰期可能延迟数小时，本来安排在夜间的任务可能被推迟到白天。以下两个变量可以让定时任务只在指定时段真正执行：

- `SCHEDULE_WINDOW_HOURS`：允许执行的**北京时间**整点，逗号分隔，如 `23` 或 `23,0`。**不配置则不限**，保持原有行为。
- `ENABLE_SCHEDULE`：填 `false` 彻底关闭定时，只保留手动触发。
- 超出窗口或开关关闭时，工作流在第一步就结束：不检出代码、不安装依赖、也不刷步，日志里会写明跳过原因。
- 这两个变量**只影响定时触发**，手动 `Run workflow` 或手机捷径触发的执行不受限制。

### 步骤 5：手动触发测试

- 前往 [Actions](../../actions)，左侧选择 `刷步数`。
- 新 fork 的仓库默认没启用工作流：点击 `I understand my workflows, go ahead and enable them`，再选 `刷步数` 点 `enable workflow`。**没启用就不会定时执行**。
- 点右侧 `Run workflow` 触发，刷新页面即可看到执行记录。
- `Run workflow` 展开后有两个可选项 `min_step` 和 `max_step`：
  - 都留空：按 `MIN_STEP`/`MAX_STEP` 随时间线性递增，和定时任务一致；
  - 填了任意一个：按填写值原样生效，不再随时间缩放，适合白天临时刷指定步数；
  - 只填一个：另一个取 `CONFIG` 中的值。

## 三、注意事项

1. 定时次数由 `run.yml` 的 cron 决定，分钟是随机值。本仓库已重构为 **0-commit 架构**：日常刷步不会产生任何提交，只有手动跑 `Random Cron` 才会更新 `run.yml`。
2. 多账户的账号和密码数量一定要对上，否则无法执行。
3. 时区别搞混：`CRON_HOURS` 和 `run.yml` 里的 cron 用 **UTC**；`SCHEDULE_WINDOW_HOURS` 用**北京时间**。
4. 如果支付宝没有更新步数，到 小米运动 -> 设置 -> 账号 -> 注销账号 -> 清空数据，然后重新登录并重新绑定第三方；建议先去[简介](#简介)里的网站测试账号是否正常。
5. 小米运动本身不会更新步数，只有关联的第三方才会同步。
6. 请 Fork [当前仓库](https://github.com/zhangyangeng/mimotion/)，避免出现不必要的 bug。
7. 注意账号是 **Zepp Life（小米运动）** 的账号，不是小米账号。
8. 步数范围随时间线性增长：10 点执行时范围为 `10/22 * 18000 ~ 10/22 * 25000`，即 8181 ~ 11363，北京时间 22 点达到最大值 18000 ~ 25000。改范围请改 `CONFIG` 里的 `MIN_STEP`、`MAX_STEP`；手动指定步数时不参与这个缩放。
9. cron 按 GitHub Actions 的资源排队，不保证百分百按点执行，延迟严重时用[步骤 4 的执行窗口](#可选限定执行窗口)兜底。
10. 接口有限制，同一 IP 登录过多账号可能返回 429，请自行测试。

## 四、查看执行记录

- 前往 [Actions](../../actions) 查看所有工作流历史：
  - `刷步数 #41: Scheduled` 是定时触发，`刷步数 #33: Manually run by xxx` 是手动触发。
- 点进某条记录，`Jobs` 里有一个 `build`，点开后主要看 `开始` 这一步：
  - 成功：日志会打印每个账号当次随机的步数；
  - 失败：按日志里的报错分析原因。
- `Random Cron` 只有手动触发，执行后会更新 `run.yml` 的 cron 并提交。失败常见原因：
  - `PAT` 配置不正确或权限不足；
  - `CRON_HOURS` 填得不对，需要逗号分隔的小时数字，如 `1,3,4,5,6,7`。
- `Random Cron` 跑完可以看 `cron_change_time` 文件，记录了触发方式、执行时间、当前与下一次的 cron：

  ```log
  trigger by: workflow_dispatch
  current system time:
  UTC: 26-12-12 15:08:21
  北京时间: 26-12-12 23:08:21
  current cron:
  UTC时间: '8 15 * * *'
  北京时间: '8 23 * * *'
  next cron:
  UTC时间: '23 15 * * *'
  北京时间: '23 23 * * *'
  next exec time: UTC(15:23) 北京时间(23:23)
  ```

## 五、同步本仓库的最新代码

- 点击仓库页面上的 `Sync fork`（找不到就用 Ctrl+F 搜），再点 `Update branch` 等待完成；如有提示按提示操作。请不要提交 pull request。
- 配置了 `AES_KEY` 的，每个仓库会保存一份 `encrypted_tokens.data`，更新代码会覆盖它。**更新前先备份**，更新完放回仓库重新提交，再触发工作流。
- 同步后请重新读一遍本文，配置项自行对比；因配置不正确导致无法运行，请自行排查。

## 六、忘记配置怎么办

- 长时间没用或忘了配置，可以手动触发 `提取配置信息` 工作流，把 `CONFIG`、`PAT`、`AES_KEY` 发送到企业微信或 telegram。**务必配置在私有群里**，避免账号密码泄露。
- 步骤：
  - 配置 Secret `INSPECT_WECHAT_HOOK_KEY`（企业微信机器人 key）；
  - 或配置 `INSPECT_TELEGRAM_BOT_TOKEN` 和 `INSPECT_TELEGRAM_CHAT_ID`（telegram 机器人）；
  - 前往 Actions，左侧选择 `提取配置信息` 手动运行，成功后配置信息会推送到上面配置的渠道。
- 两个渠道都不配置时，用日志方式：配置 Secret `INSPECT_AES_KEY`（16 位字符串，勿用弱密码），运行后从执行日志里取出 base64 字符串。
  - 用在线 AES 工具解密：CBC 模式，PKCS7 填充，密钥长度 128 bit，密钥和偏移量（iv）都是 `INSPECT_AES_KEY`；
  - 可用网站：https://www.toolhelper.cn/SymmetricEncryption/AES

## 七、清理历史提交

旧版本工作流每次刷完步数都会自动提交 `persist tokens` 或 `random cron`，fork 仓库久了会积累成百上千条无意义的提交。当前版本已改为基于 `actions/cache` 的 **0-commit 架构**，日常刷步不会再产生提交。想把历史垃圾提交清掉，可在本地执行：

```bash
# 步骤 1：先建备份分支，随时可还原
git branch backup-master

# 步骤 2：剥离所有 github-actions 的自动提交，保留你的代码修改
git filter-branch -f --commit-filter '
    if [ "$GIT_AUTHOR_NAME" = "github-actions" ] || [ "$GIT_AUTHOR_NAME" = "github-actions[bot]" ]; then
        skip_commit "$@";
    else
        git commit-tree "$@";
    fi
' HEAD

# 步骤 3：强制推送覆盖远程历史
git push -f origin master
```

> 误操作可以 `git reset --hard backup-master && git push -f origin master` 还原，确认无误后 `git branch -D backup-master` 删掉备份。

## 八、本地开发

复制配置模板并填入自己的信息：

```shell
cp .env.example .env
```

> `.env` 已在 `.gitignore` 中，不要提交到仓库，以免泄露账号密码。

创建并激活虚拟环境：

```shell
python3 -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source ./venv/bin/activate
```

安装依赖并运行：

```shell
pip install -r requirements.txt
python3 main.py
```

## 九、感谢

本项目基于 [xunichanghuan/mimotion（已被 ban）](https://github.com/xunichanghuan/mimotion) 和 [huangshihai/mimotion](https://github.com/huangshihai/mimotion) 修改，上游为 [TonyJiangWJ/mimotion](https://github.com/TonyJiangWJ/mimotion)，特此感谢。

新版本登录需要加密，感谢 [hanximeng/Zepp_API](https://github.com/hanximeng/Zepp_API/blob/main/index.php) 提供的 AES 加密密钥，可以去给作者点个 star。

如果觉得好用，请给一个免费的 [star](https://github.com/zhangyangeng/mimotion/)。
