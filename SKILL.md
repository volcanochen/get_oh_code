---
name: get-oh-code
description: 从GitCode获取OpenHarmony源代码的完整指南。涵盖repo工具安装、环境配置、manifest下载、代码同步和LFS拉取全流程。当用户需要以下操作时使用：(1) 下载OpenHarmony完整源代码，(2) 配置repo工具和环境变量，(3) 切换特定分支或标签，(4) 解决国内镜像下载问题，(5) 验证代码仓库完整性
---

# 获取OpenHarmony源代码

## 概述

本skill提供从GitCode获取OpenHarmony源代码的完整流程，包括repo工具安装、环境配置、代码下载和验证。

## 前置条件

- Linux操作系统
- Python 3.6+
- git已安装
- 网络可访问GitCode (gitcode.com)

## 完整流程

### 步骤1: 安装repo工具

首先检查repo是否已安装：

```bash
which repo || command -v repo
```

如果未安装，执行安装：

```bash
curl -s https://gitcode.com/openharmony/manifest/raw/master/tools/repo -o /usr/local/bin/repo
chmod a+x /usr/local/bin/repo
```

如果/usr/local/bin没有写权限，可以选择用户目录：

```bash
mkdir -p ~/bin
curl -s https://gitcode.com/openharmony/manifest/raw/master/tools/repo -o ~/bin/repo
chmod a+x ~/bin/repo
```

### 步骤2: 配置环境变量

检查repo所在目录是否已在PATH中：

```bash
echo $PATH | grep -q "$HOME/bin" && echo "已配置" || echo "未配置"
```

如果未配置，将repo所在目录添加到PATH：

```bash
echo 'export PATH=$PATH:~/bin' >> ~/.bashrc
source ~/.bashrc
```

验证安装：

```bash
repo --version
```

### 步骤3: 初始化manifest

确定工作目录：

如果用户已指定目标目录，使用用户指定的目录。如果未指定，创建默认目录：

```bash
mkdir -p openharmony
cd openharmony
```

基本初始化命令：

```bash
repo init -u https://gitcode.com/openharmony/manifest.git -b master --no-repo-verify
```

**分支/标签选择**：

| 参数 | 说明 | 示例 |
|------|------|------|
| `-b master` | 主分支（最新开发版本） | `-b master` |
| `-b OpenHarmony-4.0-Release` | 指定发布分支 | `-b OpenHarmony-4.0-Release` |
| `-b refs/tags/OpenHarmony-v4.0.1-Release` | 指定标签 | 需要完整refs/tags/前缀 |

**国内镜像加速**：

如果下载速度慢，可以修改manifest中的资源地址到国内镜像。编辑`.repo/manifests/default.xml`：

```bash
# 查看当前配置
cat .repo/manifests/default.xml

# 如需修改，替换远程地址
sed -i 's|https://gitcode.com/openharmony|https://gitcode.com/openharmony|g' .repo/manifests/default.xml
```

### 步骤4: 同步代码

执行代码同步：

```bash
repo sync -c
```

常用参数说明：
- `-c`: 只同步当前分支，节省空间和时间
- `-j N`: 使用N个线程并行下载（默认自动检测）
- `--force-sync`: 强制同步，覆盖本地修改

拉取LFS大文件：

首先检查git lfs是否已安装：

```bash
git lfs version
```

如果未安装，先安装git lfs：

```bash
git lfs install
```

然后拉取LFS文件：

```bash
repo forall -c 'git lfs pull'
```

### 步骤5: 验证下载结果

检查同步状态：

```bash
repo status
```

检查仓库数量和内容：

```bash
ls -la
find . -name ".git" -type d | wc -l
```

检查是否有错误：

```bash
repo sync -c 2>&1 | grep -i error
```

## 常见问题处理

### 网络超时

```bash
# 增加超时时间
repo sync -c --fetch-submodules --no-tags --prune

# 或分批同步
repo sync -c -j1
```

### LFS下载失败

```bash
# 单独处理LFS
git lfs install
repo forall -c 'git lfs pull 2>/dev/null || true'
```

### 清理重新下载

```bash
rm -rf .repo
repo init -u https://gitcode.com/openharmony/manifest.git -b master --no-repo-verify
repo sync -c
```

## 参考文档

- [OpenHarmony源码获取指南](https://gitcode.com/openharmony/docs/blob/master/zh-cn/device-dev/get-code/sourcecode-acquire.md)
- [manifest仓库](https://gitcode.com/openharmony/manifest.git)

## 更多参考

- **分支和标签选择**: 见 [references/branches.md](references/branches.md) 了解可用分支、标签及切换方法
- **故障排除**: 见 [references/troubleshooting.md](references/troubleshooting.md) 了解常见问题解决方案
