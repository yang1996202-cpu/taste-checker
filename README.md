# taste-checker · 品味自检

> 给 AI(和你自己)装一把 Paul Graham 的"严苛品味"尺子,专门对抗**回归均值**——识别"常见但正确的废话",逼向"正确且奇异"。

一个 [Claude Code](https://claude.com/claude-code) skill,基于 Paul Graham 2002 年名篇《[Taste for Makers](https://paulgraham.com/taste.html)》(创造者的品味)。

## 为什么需要它

AI 是统计模型,默认产出"概率最高的常见解"——正确,但平庸。写作、改稿、做判断时,你需要一把尺子把"均值表述"标出来。

这个 skill 把 PG 的 14 条好设计原则 + 创作三段论,变成可调用的自检流程。

## 怎么装

```bash
# 方式 A:直接 clone 到 skills 目录
git clone https://github.com/yang1996202-cpu/taste-checker.git ~/.claude/skills/taste-checker

# 方式 B:clone 到任意位置,再软链
git clone https://github.com/yang1996202-cpu/taste-checker.git ~/somewhere/taste-checker
ln -s ~/somewhere/taste-checker ~/.claude/skills/taste-checker
```

## 怎么用

在 Claude Code 里:
- 打 `/taste`
- 或说:"品一下这段" / "用 PG 的尺子量量" / "这段平庸吗" / "反均值检视"

然后贴文字。skill 会:

1. **标均值表述** — `[均值]`(AI 也会写的废话)vs `[奇异]`(只有你会这么写)
2. **三段论定位** — 你在哪层:不知不觉模仿 / 刻意原创 / 无我的正确
3. **14 条原则扫** — 挑最相关的 3-5 条,逐条指向具体句子
4. **三段输出** — 丑在哪 + 怎么破 + 一句重写示范

**调性**:严苛、不夸、不空。PG 原话:"**看到丑陋比想象美更容易**。"

## PG 14 条好设计原则(速查)

简单 · 永恒 · 解决正确的问题 · 具暗示性 · 带点幽默感 · 艰难 · 看起来容易 · 运用对称 · 模仿自然 · 是再设计 · 可以模仿 · 往往奇异 · 成批出现 · 往往大胆

## 创作三段论(核心)

> 新手**不知不觉模仿** → 有野心者**刻意原创** → 大师**"无我"**(只要正确,不问常见还是原创)

关键:**原创不是目的,正确才是**。奇异不能直接追,是"穿过好、从另一边出来"的副产物。

## 适用场景

- 改公众号 / 文章草稿(去均值化)
- 判断一个产品方案是不是"常见但平庸"
- 给 AI 生成的内容做品味把关
- 自检:我这段话是常见解,还是真正的好解

## 来源

- 原文:Paul Graham《[Taste for Makers](https://paulgraham.com/taste.html)》(2002)
- 中文版:《人工智能时代真正重要的技能:你的品味》(公众号"二哥的认知进化论")

## License

MIT
