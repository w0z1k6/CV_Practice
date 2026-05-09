# LaTeX简历构建器

本仓库展示了一个支持**多种构建方式**的LaTeX简历模板，在不同平台和工作流中提供灵活性与冗余保障。

---

## 为什么需要多种构建方式？

为同一份文档提供多种编译方式，能带来以下核心优势：

- **冗余性**：如果一种方式失败，可以轻松切换到另一种
- **平台无关性**：支持Windows、macOS和Linux全平台运行
- **灵活性**：可以选择最适合你当前环境和需求的方式
- **团队兼容性**：不同团队成员可以使用各自习惯的工具

---

## 构建方式对比

| 构建方式 | 优势 | 劣势 | 适用场景 |
|---------|------|------|---------|
| **本地构建** | - 编译速度快<br>- 即时反馈<br>- 无需联网<br>- 完整的编辑器集成 | - 需要安装LaTeX环境<br>- 需要进行环境配置<br>- 与操作系统相关 | 日常开发<br>频繁修改<br>个人项目 |
| **Docker构建** | - 环境完全一致<br>- 无需本地安装LaTeX<br>- 跨平台通用<br>- 可复现的构建结果 | - 需要安装Docker<br>- 初始设置较慢<br>- 存在容器性能开销 | 团队协作项目<br>复杂文档<br>需要环境隔离的场景 |
| **GitHub Actions构建** | - 完全自动化<br>- 持续集成支持<br>- 自动管理PDF版本发布<br>- 无需本地任何配置 | - 需要联网<br>- 不适合频繁迭代<br>- 依赖GitHub平台 | 生产环境构建<br>公开分享<br>版本控制管理 |

---

## 构建方式文档

每种构建方式都有对应的详细使用指南：

1. **[本地构建](./Readme-Local.md)**：使用VSCode/Cursor编辑器配合LaTeX Workshop插件直接在本地编译
2. **[Docker构建](./Readme-Docker.md)**：无需本地安装LaTeX，通过Docker容器完成编译
3. **[GitHub Actions构建](./Readme-GitHub-Actions.md)**：通过GitHub Actions实现自动化构建和版本发布

---

## 配置脚本

本仓库包含多个实用脚本，简化环境配置过程：

- `config_vscode_local.py`：自动生成本地LaTeX开发所需的`.vscode/settings.json`配置文件
- `config_vscode_devcontainer.py`：自动生成基于Docker的开发容器配置文件`.devcontainer/devcontainer.json`
- `docker_build.py`：跨平台Python脚本，通过Docker构建简历
- `docker_build.sh`：适用于Unix系统的Shell脚本，通过Docker构建简历

同时提供Python和Shell脚本是为了实现跨平台冗余：

- Python脚本在所有平台（Windows、macOS、Linux）上都能运行
- Shell脚本在Unix类系统上提供原生性能
- 多种工具确保无论你使用什么环境，都能成功构建简历

---

## 使用方法

```bash
# 配置VSCode本地开发环境
python config_vscode_local.py

# 配置VSCode开发容器环境
python config_vscode_devcontainer.py

# 使用Docker构建（Python脚本 - 跨平台通用）
python docker_build.py

# 使用Docker构建（Shell脚本 - 仅Unix系统）
./docker_build.sh
```

---

## 示例简历

本仓库包含一份示例简历，用于演示模板的使用效果。

## 模板资源

你也可以探索更多优秀的LaTeX简历模板：

https://www.overleaf.com/gallery/tagged/cv

## 项目仓库

https://github.com/reveurmichael/cv_latex
