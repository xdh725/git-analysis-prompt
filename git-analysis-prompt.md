# Git项目演进分析Prompt

## 分析目标

通过分析开源项目的git历史提交记录，深入理解项目从0到1的完整演进过程。重点关注：

1. **问题识别与解决**：开发者如何发现和定义问题，采用了哪些解决方案
2. **代码重构历程**：代码结构如何逐步优化，重构的动机和效果
3. **架构设计演进**：项目架构如何从简单到复杂，设计决策的演变
4. **开发思路学习**：学习优秀开发者的思考方式和解决问题的方法

## Git命令使用指南

### 1. 基础历史查询

```bash
# 查看完整提交历史（按时间倒序）
git log --oneline --all

# 查看提交历史（包含作者、日期、完整信息）
git log --pretty=format:"%h - %an, %ar : %s" --graph

# 查看指定时间范围的提交
git log --since="2020-01-01" --until="2020-12-31"

# 查看首次提交（项目起点）
git log --reverse | head -20

# 查看提交统计信息
git log --stat --summary
```

### 2. 提交详情分析

```bash
# 查看特定提交的详细信息
git show <commit-hash>

# 查看提交的代码变更（diff）
git show <commit-hash> --stat
git diff <commit-hash>^..<commit-hash>

# 查看提交涉及的文件列表
git show --name-only <commit-hash>
git show --name-status <commit-hash>
```

### 3. 文件演进追踪

```bash
# 查看文件的完整历史
git log --follow -- <file-path>

# 查看文件在特定提交时的内容
git show <commit-hash>:<file-path>

# 查看文件的变更统计
git log --stat -- <file-path>

# 查看文件何时被创建
git log --diff-filter=A -- <file-path>
```

### 4. 代码对比分析

```bash
# 对比两个提交之间的差异
git diff <commit-hash-1>..<commit-hash-2>

# 对比特定文件的变更
git diff <commit-hash-1>..<commit-hash-2> -- <file-path>

# 查看某个提交相对于前一个提交的变更
git diff <commit-hash>^!

# 查看分支间的差异
git diff <branch1>..<branch2>
```

### 5. 里程碑识别

```bash
# 查找包含特定关键词的提交（如重构、重大变更）
git log --grep="refactor" --oneline
git log --grep="重构" --oneline
git log --grep="major" --oneline

# 查找大文件变更（可能表示架构调整）
git log --stat | grep -E "^ [0-9]+ files? changed"

# 查找添加了大量代码的提交
git log --stat --pretty=format:"%h %s" | awk '/files? changed/ {print}'
```

### 6. 提交者分析

```bash
# 查看提交者统计
git shortlog -sn

# 查看特定作者的提交
git log --author="<author-name>"

# 查看提交时间分布
git log --format="%ai" | cut -d' ' -f1 | sort | uniq -c
```

## 分析维度框架

### 维度1：问题识别与解决

**分析要点：**
- 提交信息中描述的问题是什么？
- 问题是如何被发现的？（bug报告、性能问题、功能需求等）
- 解决方案的技术选型是什么？为什么选择这个方案？
- 解决方案是否优雅？是否有更好的替代方案？

**分析方法：**
```bash
# 查看包含"fix"、"bug"、"issue"的提交
git log --grep="fix\|bug\|issue" --oneline

# 查看包含"feat"、"feature"、"add"的新功能提交
git log --grep="feat\|feature\|add" --oneline

# 查看性能相关的提交
git log --grep="performance\|perf\|optimize" --oneline
```

**输出格式：**
```
问题：[问题描述]
发现方式：[如何发现]
解决方案：[技术方案]
代码变更：[关键文件]
设计考量：[为什么这样设计]
```

### 维度2：代码重构历程

**分析要点：**
- 重构的触发原因是什么？（代码质量、性能、可维护性）
- 重构涉及哪些模块？
- 重构前后的代码结构对比
- 重构是否引入了新的设计模式或架构模式？

**分析方法：**
```bash
# 查找重构相关的提交
git log --grep="refactor\|重构" --stat

# 查看大范围的文件变更（可能是重构）
git log --stat --pretty=format:"%h %s" | grep -B1 "files changed"

# 对比重构前后的代码结构
git diff <before-refactor>..<after-refactor> --stat
```

**输出格式：**
```
重构原因：[为什么重构]
重构范围：[涉及的文件/模块]
重构前结构：[简要描述]
重构后结构：[简要描述]
引入的模式：[设计模式/架构模式]
改进效果：[性能/可维护性提升]
```

### 维度3：架构设计演进

**分析要点：**
- 项目初始架构是什么样的？
- 架构如何逐步演进？
- 关键的设计决策是什么？
- 架构演进的驱动因素是什么？

**分析方法：**
```bash
# 查看项目结构的历史变化
git log --all --full-history --oneline -- <directory>

# 查看README或文档的变更（可能包含架构说明）
git log --follow -- README.md
git log --follow -- docs/

# 查看配置文件的变化（可能反映架构调整）
git log --follow -- package.json
git log --follow -- tsconfig.json
```

**输出格式：**
```
阶段：[时间/版本]
架构特点：[描述]
关键组件：[列出]
设计决策：[重要决策]
演进原因：[为什么这样演进]
```

### 维度4：开发思路学习

**分析要点：**
- 开发者如何组织代码？
- 命名规范和代码风格如何？
- 如何处理边界情况？
- 测试策略是什么？
- 文档和注释的质量如何？

**分析方法：**
```bash
# 查看测试文件的演进
git log --follow -- "**/*test*" "**/*spec*"

# 查看文档的演进
git log --follow -- "**/*.md" "**/docs/**"

# 查看代码风格的统一性
git log --stat --pretty=format:"%h %s" | head -50
```

**输出格式：**
```
代码组织：[目录结构、模块划分]
命名规范：[变量、函数、类命名]
边界处理：[错误处理、异常情况]
测试策略：[单元测试、集成测试]
文档质量：[注释、README、API文档]
```

## 分析流程

### 阶段1：项目概览

1. **获取项目基本信息**
   ```bash
   # 查看项目首次提交
   git log --reverse | head -30
   
   # 查看README了解项目定位
   git show <first-commit>:README.md
   ```

2. **识别关键里程碑**
   ```bash
   # 查看所有tag（版本发布）
   git tag -l
   
   # 查看tag对应的提交
   git log --oneline --decorate | grep tag
   ```

### 阶段2：初始阶段分析（0到MVP）

1. **分析首次提交**
   ```bash
   git show <first-commit>
   git diff /dev/null <first-commit>:<file>
   ```

2. **追踪核心功能的实现**
   ```bash
   # 找到核心文件的首个版本
   git log --diff-filter=A -- <core-file>
   
   # 查看核心功能的逐步完善
   git log --follow -- <core-file>
   ```

### 阶段3：演进阶段分析

1. **识别重构节点**
   ```bash
   git log --grep="refactor" --stat --oneline
   ```

2. **分析重大变更**
   ```bash
   # 查找变更文件数量多的提交
   git log --stat --pretty=format:"%h %s" | \
     awk '/files? changed/ {files=$1; getline; print files, $0}'
   ```

3. **追踪设计模式引入**
   ```bash
   # 查看新文件/目录的创建
   git log --diff-filter=A --stat
   ```

### 阶段4：深度分析

1. **代码质量演进**
   ```bash
   # 查看代码行数变化
   git log --stat --pretty=format:"%h %s" | \
     awk '/insertion/ {print}'
   ```

2. **依赖管理演进**
   ```bash
   git log --follow -- package.json
   git log --follow -- requirements.txt
   ```

## 输出格式规范

### 完整分析报告结构

```markdown
# [项目名称] Git演进分析报告

## 1. 项目概览
- 项目定位：[一句话描述]
- 首次提交时间：[日期]
- 初始代码规模：[文件数、行数]
- 核心功能：[列出]

## 2. 关键里程碑

### 里程碑1：[名称/版本]
- 时间：[日期]
- 提交：[commit hash]
- 主要变更：[描述]
- 解决的问题：[列出]
- 设计决策：[关键决策]

### 里程碑2：[名称/版本]
...

## 3. 问题解决案例

### 案例1：[问题标题]
- **问题描述**：[详细描述]
- **发现方式**：[如何发现]
- **解决方案**：[技术方案]
- **相关提交**：[commit hash]
- **代码变更**：
  ```diff
  [关键代码diff]
  ```
- **设计考量**：[为什么这样设计]
- **学习要点**：[可以学习的思路]

### 案例2：[问题标题]
...

## 4. 重构历程

### 重构1：[重构名称]
- **触发原因**：[为什么重构]
- **重构时间**：[日期]
- **重构范围**：[涉及的文件/模块]
- **重构前**：[结构描述]
- **重构后**：[结构描述]
- **引入的模式**：[设计模式/架构模式]
- **改进效果**：[量化或定性描述]

### 重构2：[重构名称]
...

## 5. 架构演进

### 阶段1：初始架构（[时间范围]）
- **架构特点**：[描述]
- **关键组件**：[列出]
- **设计决策**：[重要决策]
- **代码示例**：
  ```[语言]
  [关键代码]
  ```

### 阶段2：[阶段名称]（[时间范围]）
...

## 6. 开发思路总结

### 代码组织
- [观察到的代码组织方式]

### 命名规范
- [观察到的命名规范]

### 错误处理
- [错误处理策略]

### 测试策略
- [测试方法]

### 文档实践
- [文档编写方式]

## 7. 关键学习点

1. [学习点1：具体描述]
2. [学习点2：具体描述]
3. [学习点3：具体描述]
...

## 8. 推荐的深入分析方向

- [方向1]
- [方向2]
- [方向3]
```

## 实际分析示例

### 示例1：分析首次提交

```bash
# 获取首次提交hash
FIRST_COMMIT=$(git log --reverse --pretty=format:"%H" | head -1)

# 查看首次提交详情
git show $FIRST_COMMIT

# 查看首次提交的文件列表
git show --name-only $FIRST_COMMIT

# 查看首次提交的代码
git show $FIRST_COMMIT
```

**分析输出示例：**
```
首次提交分析：
- 提交时间：2020-01-15
- 提交信息：Initial commit
- 文件数量：5个
- 核心文件：
  * src/index.js (入口文件，50行)
  * src/utils.js (工具函数，30行)
  * package.json (项目配置)
- 初始架构：简单的单文件入口，工具函数分离
- 设计思路：最小化实现，功能优先
```

### 示例2：分析重构提交

```bash
# 查找重构提交
git log --grep="refactor" --oneline

# 假设找到提交 abc123
git show abc123 --stat
git diff abc123^..abc123
```

**分析输出示例：**
```
重构分析：模块化重构
- 提交：abc123
- 时间：2020-03-20
- 触发原因：代码耦合度高，难以维护
- 重构范围：
  * 将单一文件拆分为多个模块
  * 引入依赖注入模式
- 重构前：所有功能在一个文件中（500行）
- 重构后：按功能拆分为5个模块（平均100行/模块）
- 引入模式：模块化、依赖注入
- 改进效果：代码可测试性提升，维护成本降低
```

### 示例3：分析问题解决

```bash
# 查找bug修复
git log --grep="fix.*memory" --oneline

# 查看修复详情
git show <commit-hash>
```

**分析输出示例：**
```
问题解决案例：内存泄漏修复
- 问题：长时间运行后内存持续增长
- 发现方式：生产环境监控告警
- 解决方案：
  1. 使用WeakMap替代Map存储临时数据
  2. 添加事件监听器清理机制
  3. 实现对象池复用
- 相关提交：def456
- 代码变更：
  ```diff
  - const cache = new Map();
  + const cache = new WeakMap();
  + function cleanup() { ... }
  ```
- 设计考量：WeakMap自动GC，避免内存泄漏
- 学习要点：注意资源清理，合理使用数据结构
```

## 最佳实践建议

### 1. 分析顺序建议

1. **先看整体，再看细节**
   - 先了解项目全貌和关键里程碑
   - 再深入分析具体的技术决策

2. **按时间线分析**
   - 从首次提交开始，按时间顺序分析
   - 理解每个阶段的上下文

3. **重点关注转折点**
   - 重构提交
   - 架构调整
   - 重大功能添加

### 2. 分析深度控制

- **快速概览**：只看提交信息和文件变更统计
- **中等深度**：查看关键文件的diff
- **深度分析**：理解代码逻辑和设计意图

### 3. 工具辅助

```bash
# 使用git可视化工具
git log --graph --oneline --all

# 生成提交统计
git log --pretty=format:"%h %an %ad %s" --date=short > commits.txt

# 分析代码行数变化
git log --stat --pretty=format:"%h %s" | \
  awk '/insertion/ {ins+=$4} /deletion/ {del+=$4} END {print "Insertions:", ins, "Deletions:", del}'
```

### 4. 记录分析过程

建议在分析过程中记录：
- 发现的有趣提交（commit hash）
- 值得学习的代码片段
- 不理解的设计决策（后续深入研究）
- 想要尝试的实现方式

### 5. 对比分析

- 对比不同阶段的同一功能实现
- 对比重构前后的代码质量
- 对比不同开发者的实现风格

## 常见问题与解决

### Q1: 如何找到项目的核心文件？

```bash
# 方法1：查看被修改最频繁的文件
git log --pretty=format: --name-only | sort | uniq -c | sort -rg | head -20

# 方法2：查看文件大小变化
git log --stat --pretty=format:"%h %s" | grep -E "^ [0-9]+" | sort -rn
```

### Q2: 如何理解大型重构？

```bash
# 步骤1：查看重构提交的统计信息
git show <refactor-commit> --stat

# 步骤2：按文件逐个分析
git diff <before>..<after> -- <file1>
git diff <before>..<after> -- <file2>

# 步骤3：查看重构前后的项目结构
git ls-tree -r --name-only <before-commit> | head -20
git ls-tree -r --name-only <after-commit> | head -20
```

### Q3: 如何追踪某个功能的完整实现过程？

```bash
# 方法1：通过关键词搜索提交
git log --all --grep="<feature-keyword>" --oneline

# 方法2：追踪相关文件的变更
git log --follow --all -- <feature-file>

# 方法3：查看包含特定代码模式的提交
git log -S"<code-pattern>" --source --all
```

## 总结

使用这个Prompt进行Git项目分析时，应该：

1. **系统性**：按照分析流程逐步深入
2. **多维度**：从问题、重构、架构、思路等多个角度分析
3. **对比性**：对比不同阶段的实现方式
4. **学习性**：重点关注可以学习的思路和方法
5. **记录性**：及时记录发现和思考

通过这种方式分析优秀的开源项目，可以深入理解：
- 如何从零开始构建项目
- 如何识别和解决问题
- 如何进行代码重构
- 如何做出架构决策
- 优秀开发者的思维方式

---

**使用提示**：将这个Prompt提供给AI助手，配合具体的项目路径，AI将能够系统性地分析项目的git历史，生成详细的分析报告。

