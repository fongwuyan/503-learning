# 503 learning 2025 · 题库仓库

App「503 learning 2025」的远程题库。App 运行时不内置任何题目，启动后从这里拉取清单与章节，拉过的章节缓存在本机。

## 现在有什么

| 学科 | 章节 | 题目 |
|---|---|---|
| 语文 | 26 | 1034 |
| 数学 | 47 | 2868 |
| 英语 | 27 | 2064 |
| 物理 | 28 | 1000 |
| 化学 | 32 | 1260+ |
| 历史 | 19 | 1200+ |
| 道法 | 15 | 1300+ |

年级覆盖：七年级 / 八年级 / 九年级 / 高一 / 高二 / 高三。
题型覆盖：单选、多选、判断、填空、计算、问答（含主观题）。

## 目录结构

```
.
├── manifest.json              学科 / 年级 / 章节清单（App 从这里入口）
├── chinese/
│   ├── g7/ch01.json  …  ch05.json     教材同步命题
│   ├── g7/r01-七年级上册.json …         抓取的公开题库
│   └── h3/r01-2013.json …              高考真题
├── math/ english/ physics/ chemistry/ history/ daofa/
```

- `ch*.json`：按教材章节命题（每章 50 题，带真题风格来源标注）
- `r*.json`：从公开题库/真题集转换（每文件 ≤100 题，保留原始 `source`）

## 单章 JSON 格式

```json
{
  "subject": "math",
  "grade": "g7",
  "id": "ch01",
  "title": "第一章 有理数与实数",
  "questions": [
    {
      "id": "math-g7-ch01-001",
      "type": "single",
      "stem": "计算 -3+5 的结果是（　）",
      "options": ["-8", "-2", "2", "8"],
      "answer": "C",
      "analysis": "异号两数相加，取绝对值较大数的符号，再用较大绝对值减较小绝对值。",
      "difficulty": 2,
      "tags": ["有理数"],
      "source": "中考真题改编 · 2022 北京"
    }
  ]
}
```

题型与答案写法：

| type | 说明 | answer 写法 |
|---|---|---|
| `single` | 单选 | `"A"` |
| `multiple` | 多选 | `"ABD"`（顺序无关） |
| `judge` | 判断 | `"对"` / `"错"` |
| `fill` | 填空 | 多空用 `\|` 分隔；同一空的同义写法用 `;`（旧数据用 `/`，分数不会被拆） |
| `calc` | 计算 | 只写最终结果，多写法用 `;` |
| `short` | 问答/主观 | 4~6 个关键词用 `\|` 分隔，命中 60% 判对 |

## 数据来源与许可

| 来源 | 用途 | 许可 |
|---|---|---|
| [margrop/wrong-notebook-question-bank](https://github.com/margrop/wrong-notebook-question-bank) | 初中/高中分科题库转换 | 仓库 CC-BY-NC-4.0，各包许可见文件内 `license` 字段 |
| [cn-math-taxonomy](https://github.com/xiaoyang111222/cn-math-taxonomy) | 按课标知识点组织的题库（经上一仓库分发） | CC-BY-NC-4.0 |
| [rainewhk/gaokao](https://github.com/rainewhk/gaokao)（整合 GAOKAO-Bench） | 2010–2024 高考真题 | Apache-2.0 |

自行命题部分（`ch*.json`）为按中考/高考真题风格新编，`source` 统一标注「中考真题改编 / 教材同步 · 中考考点」，不冒充原题。

**仅限个人学习使用**；商用请自行核对上游许可（CC-BY-NC 禁止商业使用）。

## 维护

```bash
# 扫描目录，重新生成 manifest.json 并校验
node tools/make-manifest.js

# 从公开题库抓取并转换（幂等，已存在同名文件会跳过）
node tools/fetch-bank.js
```

`manifest.json` 的 `version` 每次改动调大，App 同步后即生效。
