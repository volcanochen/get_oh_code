# 故障排除指南

## 网络问题

### 问题: 连接超时

```
fatal: unable to access 'https://gitcode.com/...': Connection timed out
```

**解决方案**:

```bash
# 方法1: 增加超时设置
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999

# 方法2: 使用代理
git config --global http.proxy http://proxy-server:port
git config --global https.proxy https://proxy-server:port

# 方法3: 减少并行数
repo sync -c -j1
```

### 问题: SSL证书验证失败

```
SSL certificate problem: unable to get local issuer certificate
```

**解决方案**:

```bash
# 临时禁用SSL验证（不推荐长期使用）
git config --global http.sslVerify false

# 或更新CA证书
sudo update-ca-certificates
```

## Repo工具问题

### 问题: repo命令未找到

```
bash: repo: command not found
```

**解决方案**:

```bash
# 检查PATH
echo $PATH

# 手动添加
export PATH=$PATH:~/bin

# 或使用完整路径
~/bin/repo init ...
```

### 问题: repo版本过旧

```
error: repo version is too old
```

**解决方案**:

```bash
# 重新下载最新版本
curl -s https://gitcode.com/openharmony/manifest/raw/master/tools/repo -o ~/bin/repo
chmod a+x ~/bin/repo
```

## 同步问题

### 问题: 部分仓库同步失败

```
error: Cannot fetch project ...
```

**解决方案**:

```bash
# 单独同步失败的仓库
repo sync project/path

# 或强制同步
repo sync --force-sync project/path

# 清理后重新同步
rm -rf project/path
repo sync -c
```

### 问题: 本地修改冲突

```
error: Your local changes would be overwritten by merge
```

**解决方案**:

```bash
# 方法1: 暂存本地修改
repo forall -c 'git stash'

# 方法2: 放弃本地修改
repo forall -c 'git reset --hard'

# 方法3: 强制同步
repo sync --force-sync
```

## LFS问题

### 问题: LFS文件下载失败

```
LFS: Git credentials for ... not found
```

**解决方案**:

```bash
# 安装LFS
git lfs install

# 手动拉取LFS文件
cd problematic/repo
git lfs pull

# 批量处理
repo forall -c 'git lfs pull 2>/dev/null || echo "No LFS files in $(pwd)"'
```

### 问题: LFS存储空间不足

```
LFS: No space left on device
```

**解决方案**:

```bash
# 清理LFS缓存
git lfs prune

# 检查磁盘空间
df -h
```

## 磁盘空间问题

### 问题: 磁盘空间不足

OpenHarmony完整代码约需50-80GB空间。

**解决方案**:

```bash
# 检查当前空间
df -h

# 清理不需要的文件
repo forall -c 'git gc'

# 只同步当前分支（节省空间）
repo sync -c
```

## 验证检查清单

同步完成后执行以下验证：

```bash
# 1. 检查repo状态（无输出表示正常）
repo status

# 2. 统计仓库数量
find . -name ".git" -type d | wc -l

# 3. 检查是否有未同步的仓库
repo sync -c -n

# 4. 验证关键目录存在
ls -la build/ kernel/ foundation/

# 5. 检查LFS文件
find . -type l -name "*.so" -o -name "*.a" | head -20
```
