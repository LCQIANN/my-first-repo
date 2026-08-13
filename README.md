# My First Repo

> AI Agent × 生醫訊號分析 — Week 1 Git 操作練習

## 專案簡介

這是一個 Git 基礎操作的練習專案，透過實際操作熟悉版本控制的核心概念與指令。

## 學習內容

### 基本操作

| 指令 | 用途 |
|------|------|
| `git init` | 初始化儲存庫 |
| `git add` | 將檔案加入暫存區 |
| `git commit` | 建立存檔點 |
| `git branch` | 建立 / 列出分支 |
| `git checkout` | 切換分支 |
| `git push` | 推送至遠端 |

### 功能開發流程

完整走過一次業界標準的 Pull Request 工作流：

1. 從 `master` 建立功能分支 `feature/add-about-page`
2. 在功能分支上進行多次 commit
3. 推送至 GitHub 並發起 Pull Request
4. Code Review 後合併回主分支
5. 本機 `git pull` 同步

## 專案結構

```
my-first-repo/
├── README.md    # 專案說明
└── ABOUT.md     # 透過 PR 流程新增的頁面
```

## 如何在本機重現

```bash
git clone git@github.com:LCQIANN/my-first-repo.git
cd my-first-repo
git log --oneline --all --graph   # 查看完整的分支與提交歷史
```

## 分支說明

- `master` — 主分支
- `test-branch` — 基本操作練習時建立的測試分支
- `feature/add-about-page` — 功能開發練習的分支，已合併
