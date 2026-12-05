# 503 learning 2025 题库仓库

这个目录就是 App 的远程题库：把它整个推到自己的 GitHub 仓库，App 里填上仓库地址即可在线拉题。

## 一、发布到 GitHub

```bash
cd "E:\A_site\503 learning 2025\github-repo"

git init
git add .
git commit -m "init: 503 learning 2025 bank"
git branch -M main
git remote add origin https://github.com/<你的账号>/503-learning-bank.git
git push -u origin main
```

推送后在 App 里：**设置 → 题库仓库**

| 字段 | 填什么 |
|---|---|
| 仓库 | `<你的账号>/503-learning-bank` |
| 分支 | `main` |
| 题库目录 | 留空（因为 manifest.json 就在仓库根目录；如果你把整个目录放到 `bank/` 下，这里填 `bank`） |

点「保存并同步」，首页右上角的来源会变成 **在线**。

## 二、目录结构

```
.
├── manifest.json          学科与章节清单
├── chinese/ch01.json      语文 第一章（10 题）
├── chinese/ch02.json
├── math/ch01.json
├── math/ch02.json
├── english/ch01.json
├── english/ch02.json
├── physics/ch01.json
├── physics/ch02.json
├── chemistry/ch01.json
├── chemistry/ch02.json
├── history/ch01.json
├── history/ch02.json
└── daofa/ch01.json
```

当前的清单也可以直接把各学科目录放到 `bank/` 子目录里，那样 App 的「题库目录」要填 `bank`。

## 三、加题 / 加科目

1. 新建或修改 `学科目录/*.json`，格式见下。
2. 在 `manifest.json` 里登记新的章节（`id` / `title` / `file` / `count`）。
3. 把 `version` 调大（例如 `20251205` → `20251212`），App 同步后即更新。

本仓库根目录的 `node tools/make-manifest.js` 可以自动扫描学科目录重新生成 `manifest.json` 并校验字段完整性：

```powershell
cd "E:\A_site\503 learning 2025"
node tools\make-manifest.js
```

## 四、题目格式

```json
{
  "id": "math-ch01-01",
  "type": "single",
  "stem": "计算 -3 + 5 的结果是______。",
  "options": ["-8", "-2", "2", "8"],
  "answer": "C",
  "analysis": "异号两数相加，取绝对值较大的加数的符号……",
  "difficulty": 1,
  "tags": ["有理数"]
}
```

`type` 与 `answer` 的对应关系：

| type | 说明 | answer 写法 |
|---|---|---|
| `single` | 单选 | `"A"` |
| `multiple` | 多选 | `"ABD"`（字母顺序无所谓） |
| `judge` | 判断 | `"对"` / `"错"`（也认 `T/F/正确/错误`） |
| `fill` | 填空 | 多个空用 `\|` 分隔，同一空多种写法用 `/`：`"2\|4"`、`"H2O/水"` |
| `short` | 简答 | 3~5 个关键词用 `\|` 分隔，命中 60% 判对 |

填空的空位在题干里用连续 3 个以上下划线表示，例如 `"1+1=___，2+2=___"`。

## 五、注意

- 题库文件必须是 **UTF-8（无 BOM）** 的纯 JSON；不要写注释和尾逗号。
- 单个文件建议不超过 200 题，App 按章节懒加载，不占内存。
- 仓库是公开的就能直接读；私有仓库需要在 App 设置里填一个有 `repo` 读权限的 GitHub Token。
