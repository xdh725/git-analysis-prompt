# Git 项目演进分析工具

本项目包含用于分析开源项目 Git 历史的工具和示例分析报告。

## 文件说明

- `git-analysis-prompt.md`: Git 项目演进分析的完整指南和 Prompt
- `SDWebImage-Git-Analysis-Report.md`: SDWebImage 项目的完整 Git 演进分析报告

## 使用方法

### 1. 初始化 Git 仓库并提交到 GitHub

```bash
# 进入项目目录
cd /Users/xiedonghua/Desktop/AI/learn-from-github

# 初始化 Git 仓库（如果还没有）
git init

# 添加远程仓库
git remote add origin https://github.com/xdh725/git-analysis-prompt.git

# 添加文件
git add git-analysis-prompt.md
git add SDWebImage-Git-Analysis-Report.md
git add README.md

# 提交
git commit -m "Add git analysis prompt and SDWebImage analysis report

- Add git-analysis-prompt.md: Comprehensive guide for analyzing git project evolution
- Add SDWebImage-Git-Analysis-Report.md: Complete git evolution analysis of SDWebImage project
- Add README.md: Project documentation"

# 设置主分支并推送
git branch -M main
git push -u origin main
```

### 2. 如果远程仓库已存在，需要先拉取

```bash
# 如果远程仓库已有内容，先拉取
git pull origin main --allow-unrelated-histories

# 然后再推送
git push -u origin main
```

### 3. 如果遇到推送权限问题

确保你已经：
1. 在 GitHub 上创建了仓库 `git-analysis-prompt`
2. 配置了 SSH 密钥或使用 Personal Access Token
3. 有推送权限

## 项目内容

### git-analysis-prompt.md

这是一个完整的 Git 项目分析指南，包含：
- Git 命令使用指南
- 分析维度框架（问题识别、重构历程、架构演进、开发思路）
- 分析流程（项目概览、初始阶段、演进阶段、深度分析）
- 输出格式规范
- 最佳实践建议

### SDWebImage-Git-Analysis-Report.md

这是使用上述 Prompt 分析 SDWebImage 项目生成的完整报告，包含：
- 项目概览（首次提交、代码规模、核心功能）
- 关键里程碑（v5.0.0 架构升级、SwiftPM 支持、XCFramework）
- 问题解决案例（5个典型案例）
- 重构历程（4个重构案例）
- 架构演进（4个阶段）
- 开发思路总结
- 关键学习点
- 深入分析方向

## 如何使用 git-analysis-prompt.md

1. 克隆或下载你想要分析的开源项目
2. 按照 `git-analysis-prompt.md` 中的指南执行 Git 命令
3. 分析提交历史、重构、架构演进等
4. 按照输出格式规范生成分析报告

## 贡献

欢迎提交 Issue 和 Pull Request！

