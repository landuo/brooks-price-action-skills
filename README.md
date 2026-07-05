# 布鲁克斯股票价格行为 Skill

这是一个可分享的 Codex skill，用于把股票买入想法整理成价格行为交易计划：先判断盘面背景，再选择趋势、区间或反转逻辑，最后计算买点、止损、目标、R 倍数和仓位风险。

> 非官方项目，不隶属于阿尔・布鲁克斯或其出版方。仓库不包含原书 OCR、长摘录或受版权保护的正文内容，只提供原创的流程化分析指引。内容仅用于教育和研究，不构成投资建议。

## 包含的 Skill

- `brooks-price-action-stock-plan`

## 从 GitHub 安装

上传到 GitHub 后，把 `<owner>/<repo>` 替换成你的仓库地址：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/<repo> \
  --path skills/brooks-price-action-stock-plan
```

安装后重启 Codex。

## 使用示例

```text
使用 $brooks-price-action-stock-plan 分析 002409.SZ 的日线。
先判断盘面背景，再选择趋势、区间或反转逻辑，
最后给出买点、止损、目标、R 倍数，以及这笔计划是否值得做。
```

## 许可

本仓库原创 skill 指令采用 MIT License。该许可不授予复制第三方书籍、图表、行情数据、付费研报或其他受保护内容的权利。
