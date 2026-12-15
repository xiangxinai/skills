# 象信 AI Agent Skills

让编程智能体（Claude Code、Codex、Cursor 等）学会正确使用 [象信 AI 系统一 API](https://docs.xiangxinai.cn)：把「分类 / 打分 / 是非判断 / 图片定位 / 原文片段定位」这类决策交给象信（`xiangxin`），一次调用拿到带校准概率的结构化答案。

支持视频、音频和文本联合判断。例如，把开箱视频、客服录音和商品页描述放在同一次请求中，核对三方提供的机身颜色，区分一致、冲突和证据不足。

## 安装

**Claude Code**

```bash
claude plugin marketplace add xiangxinai/skills
claude plugin install xiangxin@xiangxinai
```

**其他智能体**

```bash
npx skills add xiangxinai/skills --skill xiangxin
```

也可以直接阅读 [`skills/xiangxin/SKILL.md`](skills/xiangxin/SKILL.md)，或把它放进你智能体的技能目录。

官网提供同一份 [SKILL.md](https://docs.xiangxinai.cn/skills/xiangxin/SKILL.md)。例如，可以要求智能体「用 Span 在一批工单中定位所有收件人姓名，按返回的位置高亮原文」。

## 相关链接

- 文档：https://docs.xiangxinai.cn
- 控制台（注册即送 ¥5 额度）：https://console.xiangxinai.cn
- Python SDK：`pip install xiangxin-sdk` · [源码](https://github.com/xiangxinai/xiangxin-sdk-python)
- JavaScript SDK：`npm install @xiangxinai/sdk` · [源码](https://github.com/xiangxinai/xiangxin-sdk-js)

许可：Apache-2.0
