---
name: xiangxin
description: 设计、审查和调试象信 AI 系统一 API 集成。用于文本、图片、音频和视频的联合理解与结构化判断、分类路由、证据抽取和定位，选择 Choice、Score、Noul、Box 或 Span，或使用 xiangxin-sdk、@xiangxinai/sdk、XIANGXIN_API_KEY 时。
---

# 使用象信 AI 构建判断流程

象信接收应用提供的状态（`state`）和一组独立问题（`questions`），一次返回以问题 ID 为键的结构化答案。请求模型名使用 `xiangxin`。先写出业务分支，再决定每个分支需要问什么。例如，客户是否明确要求退货交给模型，订单是否已退款从数据库查，两者怎样决定下一步写在代码里。给信息不足、没有匹配和 API 失败分别留出处理路径。

## 选择问题类型

| 要拿到的结果 | 类型 | 代码读取什么 |
| --- | --- | --- |
| 在互斥候选中选一项 | Choice | `choice` 是选项键，`probabilities` 给出各选项的概率。目标可能缺席时，设计“其他”选项或另问 Noul。 |
| 在有序档位上衡量程度 | Score | `score` 是档位序号的加权平均；查看 `probabilities` 可区分集中在中间档和两端各占一半。 |
| 某个陈述是否成立 | Noul | `noul` 是“是”的概率。多个条件可同时成立时，每个条件单独问。 |
| 一张图片中某个目标的位置 | Box | `box.left/top/right/bottom` 是归一化坐标。请求中提供图片资产；Box 总会给框，目标可能缺席时用同请求的 Noul 判断是否采用。 |
| 文本里所有符合描述的原文片段 | Span | `spans` 给出零到多个匹配的位置、原文和逐段置信度，用于提取、打码或高亮。 |

## 视频、音频与文本联合判断

需要对照画面、口述和文字时，把证据放在同一个 `state`，在同一道题里写清比较对象和判据。有声视频直接上传一次，服务会读取第一条音轨。只有另有录音时才额外传 `audio`。仅判断声音时可单独传录音并说明关注语音内容还是环境声。

- 含音频或视频的请求中，所有题目只能用 Choice、Noul 或 Score。需要 Box 时另取静帧作为图片请求，需要 Span 时另传文字稿，偏移量对应文字稿。
- 顶层 `assets` 用唯一标记声明文件，每个标记至少引用一次。音视频标记只能出现在 `state` 的字符串值里。`instructions` 和 `criteria` 用字段名指向素材。多题共享同一字段，重复引用会重复计算媒体用量。

例如，核对商品页、开箱视频和客服录音中的手机颜色。准备 `unboxing.mp4` 和 `support.wav`，设置 `XIANGXIN_API_KEY`。multipart 的第一段是 JSON `request`，后续文件段名各自对应一个 `part`。

```bash
curl -sS --fail-with-body https://api.xiangxinai.cn/v1/systemone \
  -H "Authorization: Bearer $XIANGXIN_API_KEY" \
  -F 'request={
    "model": "xiangxin",
    "state": {"listing": "机身颜色为蓝色", "clip": "<unboxing>", "call": "<support>"},
    "assets": {
      "<unboxing>": {"type": "video", "format": "mp4", "part": "video-file"},
      "<support>": {"type": "audio", "format": "wav", "part": "audio-file"}
    },
    "questions": {
      "color": {
        "type": "choice",
        "instructions": "对照 listing 的描述、clip 画面中的手机机身和 call 中客服确认的机身颜色，三者是否一致？忽略保护壳和包装颜色。",
        "criteria": {
          "match": "三方颜色均明确且相同",
          "conflict": "至少两方明确指向不同颜色",
          "unclear": "未发现明确冲突，但至少一方颜色无法确定"
        }
      }
    }
  };type=application/json' \
  -F 'video-file=@unboxing.mp4;type=video/mp4' \
  -F 'audio-file=@support.wav;type=audio/wav'
```

读取 `answers.color.choice` 和 `answers.color.probabilities`。将 `unclear` 分给人工复核。若口述来自视频同期声，删去 `call`、对应资产和录音文件段，把题中的“call 中客服确认的”改为“clip 同期声中说出的”。

改用 JSON 时，用 `data_base64` 替换每个 `part`，填标准 base64，保留补位，去掉换行和 `data:` 前缀。文件较大时优先用 multipart。

- 音视频每段 0.5–120 秒，单文件最多 16 MiB。HTTP 请求体（含包装）、媒体原文件合计、引用展开后的请求各有 32 MiB 上限。
- 音频支持 PCM WAV、FLAC、MP3，采样率 8–48 kHz。视频支持 MP4、MOV、WebM、MKV，每请求最多 4 个视频，宽高各 128–1280 像素，每帧最多 921600 像素，最高 30 fps。
- 视频约每秒取 2 帧，整段最多 64 帧。核对短暂动作时，剪出包含前后语境和同期声的片段。关键画面缺失或语音听不清时，保留证据不足的选项。

## Span：从原文定位到字符

向 `POST https://api.xiangxinai.cn/v1/systemone` 发送以下 JSON，请求头使用 `Authorization: Bearer $XIANGXIN_API_KEY` 和 `Content-Type: application/json`。每道 Span 题用 `instructions` 描述一类目标及其边界，省略 `criteria`。它搜索 state 中的字符串值，JSON 键名和图片中的文字不在搜索范围内。

```json
{
  "model": "xiangxin",
  "state": {"messages": [{"text": "📦收件人：张伟，周五送达。"}]},
  "questions": {
    "recipients": {"type": "span", "instructions": "找出所有收件人的姓名，只取姓名本身。"},
    "has_delivery_day": {"type": "noul", "instructions": "留言是否指定了送达日期或星期几？"}
  }
}
```

对应的 `answers.recipients` 示例（概率为示意）：

```json
{
  "type": "span",
  "spans": [
    {"path": "/messages/0/text", "start": 5, "end": 7, "text": "张伟", "confidence": 0.98}
  ],
  "confidence": 0.99
}
```

- 用 JSON Pointer 的 `path` 在原始 state 中取字符串。根字符串的路径为 `""`；路径段中 `~1` 表示斜线，`~0` 表示波浪号。
- `start` 包含、`end` 不包含，单位是 Unicode 码点。Python 用 `value[start:end]`；JavaScript 用 `Array.from(value).slice(start, end).join("")`。上例开头的 emoji 算一个码点。
- 无匹配时 `spans` 为空数组。外层 `confidence` 衡量是否存在目标，每段的 `confidence` 衡量该段匹配。评测脱敏时同时看漏标和边界偏差；批量替换时按路径分组，合并重叠区间，再从后往前改。
- 需要原文及位置直接问 Span；有固定候选且需选出规范化值时用 Choice。SDK 版本的类型声明若没有 Span，可直接发送上面的 HTTP 请求。更多例子见 [Span 文档](https://docs.xiangxinai.cn/primitives/span.md)。

## 设计 state 和问题

1. **从动作倒推输入。** 把路由或操作条件列出来。金额、日期、权限、精确查表由代码计算；语言意图、画面与口述是否一致、文本边界交给模型。每道题都应有一个消费其答案的分支。
2. **让问题能凭所给材料回答。** 给对话标明说话人，保留会改变判断的上下文，解释内部简称。把已知事实作为有意义的 JSON 字段传入，在题中用反引号引用路径。检查截断后是否丢了否定词、说话人或被引用的内容。
3. **问可观察的事实，每题一个判断。** “客户问退款政策”与“客户要求给这笔订单退款”可以用这样的具体反例区分。模型看得到选项名，看不到问题 ID。把完整问题写进 instructions，用有意义的键命名选项；给每档 Score 写一个能独立理解的情形。
4. **共享 state 的问题合并请求。** 每题独立求值，不能引用另一题的答案。可以同时问“是否要求退货”和“指的是哪件商品”，在代码里按需采用后者。下一题需要新证据、依赖上一步确定的候选，或共享上下文经验证会干扰判断时，再拆分请求。
5. **按用途读取概率。** Choice 的最高概率选项适合作为默认结果；分布的集中程度与业务准确率需要分别评估。给 Noul 的中间区间设计复核或补充信息的路径。用自己的标注数据衡量不同阈值下的错误率和覆盖率。

## SDK 接入

### Python SDK

```bash
pip install xiangxin-sdk      # 或 uv add xiangxin-sdk；Python ≥ 3.10
export XIANGXIN_API_KEY=sk-xx-...
```

```python
from xiangxin import XiangxinClient, Choice, Score, Noul

with XiangxinClient(model="xiangxin") as client:          # 读取 XIANGXIN_API_KEY / XIANGXIN_BASE_URL
    resp = client.system_one(
        state={"工单": ticket_text},
        questions={
            "category": Choice(instructions="`工单` 属于哪类诉求？",
                               criteria={"退换货": "退货、换货、退款", "物流": "发货、配送、签收", "其他": None}),
            "anger": Score(instructions="`工单` 中客户的不满程度",
                           criteria=["平静", "有些不满", "明显生气", "非常愤怒"]),
            "urgent": Noul(instructions="客户是否要求当天或尽快处理？"),
        },
    )

cat = resp.answers["category"]      # .choice / .probabilities / .confidence
anger = resp.answers["anger"]       # .score / .legend / .probabilities / .confidence
urgent = resp.answers["urgent"].noul
print(resp.model, resp.usage.input_tokens)
```

异步：`from xiangxin import AsyncXiangxinClient`，`async with AsyncXiangxinClient(model="xiangxin") as client: resp = await client.system_one(...)`。批量处理时用 `asyncio.Semaphore` 控制并发。

异常（均可从 `xiangxin` 导入）：`AuthenticationError`(401)、`InsufficientBalanceError`(402，余额不足，请去控制台充值)、`NotFoundError`(404 模型不存在)、`UnprocessableEntityError`(422 请求不合法)、`RateLimitError`(429)、`OverloadedError`(529)、`InternalServerError`(5xx)、`APIConnectionError`、`APITimeoutError`；基类 `APIError`（`.status_code`、`.detail`）< `XiangxinError`。SDK 默认对 429/529/5xx 做指数退避重试并尊重 `retry-after`（`RetryPolicy`）。**不要**再在外面套一层重试循环。

### JavaScript / TypeScript SDK

```bash
npm install @xiangxinai/sdk   # 或 pnpm add / yarn add / bun add；Node.js ≥ 18、Deno、Bun，零依赖
export XIANGXIN_API_KEY=sk-xx-...
```

```ts
import { XiangxinClient, choice, noul, score } from '@xiangxinai/sdk'

const client = new XiangxinClient({ defaultModel: 'xiangxin' })        // 读取 XIANGXIN_API_KEY / XIANGXIN_BASE_URL
const { answers, usage, model } = await client.systemOne({
  state: { 工单: ticketText },
  questions: {
    category: choice('`工单` 属于哪类诉求？', { 退换货: '退货、换货、退款', 物流: '发货、配送、签收', 其他: null }),
    anger: score('`工单` 中客户的不满程度', ['平静', '有些不满', '明显生气', '非常愤怒']),
    urgent: noul('客户是否要求当天或尽快处理？'),
  },
})
answers.category.choice      // 类型为 '退换货' | '物流' | '其他'
answers.anger.legend['3']    // '非常愤怒'
answers.urgent.noul
```

- 方法名是 `systemOne({ state, questions, model? }, { timeout?, retry?, headers?, signal? })`，`client.models.list()` 返回 `ModelCard[]`；`.withResponse()` 得到 `{ data, response, requestId }`。
- 问题直接写在调用处（或用 `choice()` / `score()`），TypeScript 才能把选项名推断成字面量；不要先赋给宽类型的变量。
- 错误类与 Python 同名（`status` 而非 `status_code`），另有 `PermissionDeniedError`(403)、`APIUserAbortError`（`AbortSignal` 取消）；`RateLimitError.retryAfter` 为秒。超时单位是毫秒（默认 30000）。
- **只在服务端使用**（Node.js / 边缘函数）。不要把 API 密钥放进浏览器代码；前端请走自己的服务端代理。SDK 在浏览器中默认拒绝创建客户端。

## 评测与排错

- 用有代表性的正例、容易混淆的反例和空结果分别验证。对 Span 加上多处匹配、嵌套字段和 emoji，并核对按位置切出的文本是否等于返回的 `text`。
- 需要在线试跑时，使用任务已获授权的数据和调用额度。用同一 state 在一次请求里比较两种问法，逐条看答案，再用未参与调试的样本复测。API 失败应作为调用错误处理。
- 错例先查实际发送的请求，再检查上下文、候选是否齐全、问题是否混合了多个判断，最后调整措辞。保留可复现的脱敏样本和规则版本。避免按单个错例硬编码阈值，或在测试里要求概率精确相等。

## 按任务查文档

接口字段、SDK 版本、限额、价格以及模型更新以象信在线文档为准。无法访问时，核对已安装 SDK 的类型声明或本地文档。

- 查协议与上传格式：[HTTP API](https://docs.xiangxinai.cn/api.md)、[图片](https://docs.xiangxinai.cn/images.md)、[音频](https://docs.xiangxinai.cn/audio.md)、[视频](https://docs.xiangxinai.cn/video.md)、[Box](https://docs.xiangxinai.cn/primitives/box.md)、[SDK](https://docs.xiangxinai.cn/sdk.md)。
- 设计应用：[系统一集成](https://docs.xiangxinai.cn/concepts/how-to-build-with-system-one.md)、[推测式扇出](https://docs.xiangxinai.cn/patterns/fan-out.md)、[组合评分](https://docs.xiangxinai.cn/patterns/composite-scoring.md)。
- 按场景找例子：[意图路由](https://docs.xiangxinai.cn/patterns/intent-routing.md)、[函数调用](https://docs.xiangxinai.cn/cookbooks/function_calling.md)、[实战手册](https://docs.xiangxinai.cn/cookbooks.md)、[文档索引](https://docs.xiangxinai.cn/llms.txt)。

<!-- Integration guidance adapted from typesafe-ai/skills v0.6.2 (302eea6).
MIT License

Copyright (c) 2026 TypeSafe AI

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
-->
