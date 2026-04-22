---
title: 手动安装uv指南
date: 2026-04-22 19:10:00
tags: [Python, 开发工具, 教程]
categories: [技术]
---

# 手动安装uv指南

## 前言

uv是一个现代化的Python包安装器和虚拟环境管理工具。本文档将指导您如何通过手动下载的方式安装uv，适用于Linux、macOS和Windows系统。

## 系统要求

- Linux、macOS或Windows操作系统
- 至少2GB可用磁盘空间
- 基本的命令行操作能力

## 安装步骤

### 第一步：下载uv二进制文件

1. 访问uv官方发布页面（通常为GitHub Releases）
2. 根据您的操作系统选择合适的版本：
   - Linux: `uv-x86_64-unknown-linux-gnu.tar.gz`
   - macOS: `uv-x86_64-apple-darwin.tar.gz` 或 `uv-aarch64-apple-darwin.tar.gz`（Apple Silicon）
   - Windows: `uv-x86_64-pc-windows-msvc.zip`

### 第二步：解压文件

**Linux/macOS:**

```bash
# 进入下载目录
cd ~/Downloads
# 解压文件（根据实际文件名调整）
tar -xzf uv-*.tar.gz
```

**Windows:**

- 右键点击下载的ZIP文件，选择"全部解压缩"
- 或使用PowerShell命令：

```powershell
Expand-Archive -Path uv-*.zip -DestinationPath uv-extracted
```

### 第三步：选择安装目录

根据uv官方推荐，优先级顺序如下：

1. `$XDG_BIN_HOME` - 如果设置了此环境变量
2. `$XDG_DATA_HOME/../bin` - 次优先选择
3. `$HOME/.local/bin` - **默认推荐目录**

**推荐操作：**

```bash
# 创建默认安装目录
mkdir -p $HOME/.local/bin
```

### 第四步：移动文件到安装目录

**Linux/macOS:**

```bash
# 移动解压后的文件
mv uv uvx $HOME/.local/bin/
# 赋予执行权限
chmod +x $HOME/.local/bin/uv
chmod +x $HOME/.local/bin/uvx
```

**Windows:**

- 将解压出的`uv.exe`和`uvx.exe`复制到：
- `%USERPROFILE%\AppData\Local\uv\`
- 或任意您选择的目录

### 第五步：配置环境变量

**Linux/macOS:**

```bash
# 编辑Shell配置文件
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
# 或对于zsh用户：>> ~/.zshrc
# 重新加载配置
source ~/.bashrc
```

**Windows:**

1. 打开"系统属性" → "环境变量"
2. 在"用户变量"中找到"Path"
3. 点击"编辑" → "新建"
4. 添加uv的安装路径（如：`C:\Users\用户名\AppData\Local\uv`）
5. 点击"确定"保存

### 第六步：验证安装

**所有系统通用验证命令：**

```bash
uv --version
```

**预期输出：**

```
uv 0.x.x
```

如果显示版本号，说明安装成功！

## 常见问题解决

### 问题1：命令未找到

**症状：** `uv: command not found`

**解决：** 确认环境变量配置正确，重启终端或执行`source`命令

### 问题2：权限不足

**症状：** `Permission denied`

**解决：** 在Linux/macOS上执行`chmod +x uv`添加执行权限

### 问题3：文件路径错误

**检查：** 确认文件确实存在于安装目录中

```bash
ls $HOME/.local/bin/uv
```

## 卸载指南

如需卸载uv，只需删除相关文件：

```bash
# 删除二进制文件
rm $HOME/.local/bin/uv
rm $HOME/.local/bin/uvx
# 从环境变量中移除（如果添加了）
# 编辑~/.bashrc或~/.zshrc，删除对应的PATH配置行
```

## 结语

通过以上步骤，您已经成功手动安装了uv工具。uv作为现代化的Python包管理工具，将为您提供更快的依赖解析和安装体验。

如需进一步了解uv的使用方法，请参考官方文档或执行`uv --help`查看帮助信息。
