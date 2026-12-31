# 三国副官

《全面战争：三国》单人史实战役里，用嘴下令的副官。

![本体下载](https://img.shields.io/github/downloads/scz03z22/tw3k-ai-adviser/tw3k-adviser.zip?label=%E6%9C%AC%E4%BD%93%E4%B8%8B%E8%BD%BD&color=b3261e&displayAssetName=false) ![语音包下载](https://img.shields.io/github/downloads/scz03z22/tw3k-ai-adviser/tw3k-adviser-voice.zip?label=%E8%AF%AD%E9%9F%B3%E5%8C%85%E4%B8%8B%E8%BD%BD&color=555555&displayAssetName=false)

| | |
| --- | --- |
| ![卖粮](img/sell.jpg) | ![签约](img/sign.jpg) |
| 「全部卖。」9 家挨个成交，进账 4245 金 | 「全部签了。」连签 15 家通行权，进账 12251 金 |
| ![点改革](img/reform.jpg) | ![打仗](img/battle.jpg) |
| 「那帮我点了吧。」推荐的改革点亮 | 「将领给我。」自己只带 3 名将领，其余 18 队归副官 |

## 下载

| 文件 | 大小 | 要不要下 | 百度网盘 |
| --- | --- | --- | --- |
| [tw3k-adviser.zip](https://github.com/scz03z22/tw3k-ai-adviser/releases/latest/download/tw3k-adviser.zip) | 约 3 MB | 必下 | [本体](https://pan.baidu.com/s/11JFv17lH-uomrcLdximoFg?pwd=tw3k) |
| [tw3k-adviser-voice.zip](https://github.com/scz03z22/tw3k-ai-adviser/releases/download/voice-1/tw3k-adviser-voice.zip) | 854 MB | 想用嘴下令再下。识别在你自己电脑上跑，不联网 | [语音包](https://pan.baidu.com/s/1byt8CVuC1_vYcq8mmTE4xg?pwd=tw3k) |

GitHub 下不动就点最右边一列，提取码都是 `tw3k`。

要 64 位 Win10 / Win11 和 Steam 版三国。不用 Mod 管理器，不改游戏目录。

## 安装

1. 解压 `tw3k-adviser.zip` 到任意文件夹。
2. 用语音的话，把 `tw3k-adviser-voice.zip` 也解压，整个「语音包」文件夹放到「三国副官.exe」旁边。
3. 双击「三国副官.exe」，点「启动游戏」。Steam 没开时它会先帮你打开，登录好再开游戏。按钮显示「选择游戏」时，选游戏根目录里的 Three_Kingdoms.exe。
4. 新开或读取单人史实战役，到自己的回合，点左上角「军议」，或按 **Alt + Q**。
5. 长按 **B** 说话，松开发送。也可以打字。

程序没有数字签名。Windows 弹出「已保护你的电脑」时，点「更多信息 → 仍要运行」。

游戏每次都要从副官里启动，直接从 Steam 启动连不上。

## 能干什么

- **外交**　卖粮、买粮、贸易协定、通行权、互不侵犯，一句话把能谈的都问一遍，价高的排前面，点头就签。物品能一次卖好几样，每样各找出价最高的那家。
- **内政**　哪座城能升级、升完多了什么，列给你看，照单开工。改革说效果就行，不用报名字。自己的城正被围着，结束回合前会先拦一下。
- **用人**　招人、编队、补兵，问谁快待不住了。
- **打仗**　野战、攻城、守城都能全军交给它，也能只交一部分，自己带将领。后到的援军它会自己接上，镜头也能让它拍。守城放了火油，敌人踩上来它会点。
- **改了游戏的地方**　灭了谁，就能招谁的特殊兵种；同一支军队里的将领能互换兵牌。

## 接 AI（可选）

卖粮比价、签约、升级建筑、招人、点改革、野战托管都不用 AI。想让它分析局势、出主意，下面选一种。

| 用谁家的 | 要做什么 | 花谁的钱 |
| --- | --- | --- |
| GPT | 装 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/windows/windows-app)，登录 | 你的 ChatGPT 额度 |
| Claude | 装 [Claude Code](https://code.claude.com/docs/en/cli-reference)，运行 `claude auth login` | 你的 Claude 额度 |
| Gemini | 装 [Antigravity CLI](https://antigravity.google/docs/cli/headless/)，运行 `agy login` | 你的 Antigravity 额度 |
| 国产模型 | 填自己的平台密钥，展开下面那栏 | 你在那家平台的余额 |

装好以后，在游戏里点「军议 → 设置 → 接入客户端」选它。

<details>
<summary>DeepSeek、通义千问、智谱、豆包、Kimi 等国产模型怎么接</summary>

1. 按 **Alt + Shift + Q** 打开副官窗口，点右上角齿轮。
2. 「问答客户端与模型」选「DeepSeek 等国产模型 · 自己填密钥」，再选平台。
3. 点「去拿密钥」，浏览器会打开那家的密钥页。登录，新建，复制。
4. 粘进「密钥」框，点「测试连接」。看到「连上了」，点「保存并返回」。

以后换平台，在游戏里点「军议 → 设置 → 接入客户端」就行。

| 平台 | 密钥在哪拿 | 默认型号 | 先知道这几点 |
| --- | --- | --- | --- |
| DeepSeek | [密钥页](https://platform.deepseek.com/api_keys) | DeepSeek Flash | 先[实名](https://platform.deepseek.com/)、[充值](https://platform.deepseek.com/top_up)。怕花超，可以在[项目页](https://platform.deepseek.com/projects)设每月上限 |
| 智谱 GLM | [密钥页](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) | GLM 4.7 Flash（免费） | 要建「标准 API Key」，套餐的 Key 不通用 |
| 通义千问 | [密钥页](https://bailian.console.aliyun.com/cn-beijing/model/settings/api-key) | Qwen 3.8 Flash | 先[实名](https://myaccount.console.aliyun.com/cert-info)。有免费额度，不想被扣钱就打开「[免费额度用完即停](https://bailian.console.aliyun.com/cn-beijing/costing-balance/free-quota)」。`sk-sp-` 开头的套餐 Key 不能用 |
| 豆包 | [密钥页](https://ark.volcengine.com/region:cn-beijing/apiKey) | 豆包 Seed 2.1 Lite | 先到「[开通管理](https://ark.volcengine.com/region:cn-beijing/openManagement)」开通型号。勾「安心体验模式」就只用免费额度，用完自动停 |
| 硅基流动 | [密钥页](https://cloud.siliconflow.cn/account/ak) | DeepSeek V4.1 Flash | 先[实名](https://cloud.siliconflow.cn/account/authentication)、充值。2026 年 12 月 9 日 20 点前建的旧 Key，2027 年 1 月 1 日失效 |
| Kimi | [密钥页](https://platform.kimi.com/console/api-keys) | Kimi K3.1 Pro | 先实名，最低充 10 元。累计不到 50 元时每分钟只能问 3 次。关不掉思考，会慢一些 |
| MiniMax | [密钥页](https://platform.minimax.cn/console/keys) | DeepSeek Flash | 要建按量付费的「API Key」，不是「订阅 Key」。它家自己的型号关不掉思考，会慢一些，所以默认用平台上的 DeepSeek |
| 本机 Ollama | 不用密钥，[下载](https://ollama.com/download) | 你自己下的模型 | 免费。会和游戏抢显存，要在 Ollama 设置里把上下文长度调到 16K 以上 |
| 其他接口 | 看那家文档 | 自己填 | 兼容 OpenAI 对话接口的都行 |

各家价格：[DeepSeek](https://api-docs.deepseek.com/zh-cn/quick_start/pricing)、[通义千问](https://help.aliyun.com/zh/model-studio/model-pricing)、[Kimi](https://platform.kimi.com/docs/pricing/limits)。型号和价格会变，以平台页面为准。

**问一句大概多少钱**　副官每问一句，会带上约 1 万字的局面资料。照 2026 年 12 月 24 日的价目估，DeepSeek Flash、Qwen 3.8 Flash、豆包 Lite 都是 1 分钱上下（DeepSeek 工作日白天高峰翻倍），GLM 4.7 Flash 免费。这是估算，以平台账单为准。

**密钥安全**　密钥只存在你自己的电脑上，用当前 Windows 用户加密。副官只把它发给你填的那个地址。别把密钥发给别人，也别截图带出来。

**用不了怎么办**

| 副官提示 | 怎么办 |
| --- | --- |
| 密钥不对或已失效 | 回平台重新复制，或新建一个 |
| 余额或免费额度用完了 | 去平台充值，或换一款免费的 |
| 说用不了「某型号」 | 多半没开通、没实名，或那款下架了。点「刷新」换一款 |
| 连不上，或没连上本机的 Ollama | 看网络。Ollama 要先打开 |
| 正在限流或繁忙 | 等一分钟再问 |
| 等太久没答完，或没写出正文 | 把「思考强度」调低，或换个快一点的型号 |

</details>

## 换立绘

默认跟着模型走：GPT 是 Astra，Claude 是 Fable，Gemini 是 Neon，国产模型没有专属的，不显示。

想固定用一张：按 **Alt + Shift + Q**，点左上角的头像，三张图里点一张，当场换，国产模型也能用。想换哪个模型都一样，再点「所有模型都用它」。

想用自己的图：同一栏点「自己的图」。PNG、JPG、BMP 都行，透明背景、竖着的全身图最好看。文件名 1 到 8 个字时，就是副官的名字。游戏里要等下次从副官启动才换上。

## 还没做的

伏击、演义模式、多人。

守城和点火油是 0.3.0 新做的，真仗打得还不多，用之前先快存一个。城上自带投石车、弩车的城，它还不会躲，先自己指挥。

## 用着有问题

在这里开 Issue，或者去 B 站视频下面留言。

玩家自制，和 Creative Assembly、世嘉无关。
