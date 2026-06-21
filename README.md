# 🧰 AI Skills Collection

我的 AI Agent Skill 合集，统一管理所有已安装的 Skills。

## 📦 目录结构

```
ai-skills/
├── khazix/              # Khazix 系列（5 个）
│   ├── aihot/           # AI 热点日报查询
│   ├── hv-analysis/     # 横纵分析法，万字研究报告
│   ├── khazix-writer/   # 卡兹克口吻写公众号
│   ├── neat-freak/      # 文档/记忆同步
│   └── storage-analyzer/# 磁盘清理报告
│
├── nature/              # Nature 学术系列（11 个）
│   ├── nature-academic-search/  # 文献检索（PubMed/CrossRef/arXiv）
│   ├── nature-citation/         # 引用格式化
│   ├── nature-data/             # Data Availability 声明
│   ├── nature-figure/           # 科研绘图（Python/R）
│   ├── nature-paper-to-patent/  # 论文转中国专利
│   ├── nature-paper2ppt/        # 论文转 PPT
│   ├── nature-polishing/        # 论文润色
│   ├── nature-reader/           # 论文精读
│   ├── nature-response/         # 回复审稿人
│   ├── nature-reviewer/         # 模拟审稿
│   └── nature-writing/          # 论文写作
│
├── humanizer/           # AI 降重/人性化系列（5 个）
│   ├── humanizer-zh/            # 中文 AI 降重（31.1K 安装）
│   ├── humanizer/               # 英文 AI 降重 + 语音校准
│   ├── humanize-academic-writing/# 英文学术写作降重
│   ├── remove-ai-style/         # 中英文去 AI 风格
│   └── content-rewrite/         # 多平台内容分发
│
├── paperspine/          # PaperSpine 论文写作套件（12 个）
│   ├── paper-spine/             # 主入口，全流程
│   ├── paper-spine-ui/          # 配置界面
│   ├── paper-spine-intake/      # 素材摄入
│   ├── paper-spine-research/    # 文献研究
│   ├── paper-spine-citation/    # 引用管理
│   ├── paper-spine-rewrite/     # 改写已有论文
│   ├── paper-spine-build/       # 从素材构筑论文
│   ├── paper-spine-latex/       # LaTeX 生成/检查/PDF
│   ├── paper-spine-audit/       # 审计完整性
│   ├── paper-spine-translate/   # 翻译（中英文）
│   ├── paper-spine-humanize/    # 降重/人性化
│   └── paper-spine-update/      # 更新安装
│
├── find-skills/         # Skill 搜索发现工具
│
└── README.md
```

## 📊 统计

| 分类 | 数量 | 用途 |
|------|------|------|
| Khazix | 5 | 日常工具（资讯、写作、清理） |
| Nature | 11 | 学术论文全链路 |
| Humanizer | 5 | AI 降重/人性化 |
| PaperSpine | 12 | 论文全流程写作 |
| find-skills | 1 | Skill 搜索发现 |
| **总计** | **34** | |

## 🔗 相关仓库

- [Khazix Skills 原仓库](https://github.com/KKKKhazix/khazix-skills)
- [Nature Skills 原仓库](https://github.com/Yuan1z0825/nature-skills)
- [PaperSpine](https://github.com/wubing2023/paperspine)（单独安装）

## 📝 安装方式

```bash
# 克隆仓库
git clone https://github.com/yuanan1945/ai-skills.git

# 链接到 Claude Code
for skill in ai-skills/khazix/* ai-skills/nature/* ai-skills/humanizer/*; do
  ln -s "$(pwd)/$skill" ~/.claude/skills/$(basename $skill)
done

# 链接到 Codex
for skill in ai-skills/khazix/* ai-skills/nature/* ai-skills/humanizer/*; do
  ln -s "$(pwd)/$skill" ~/.codex/skills/$(basename $skill)
done
```

## 📄 许可证

各 Skill 遵循原仓库的许可证。
