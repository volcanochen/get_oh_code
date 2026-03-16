# OpenHarmony 分支和标签参考

## 常用分支

| 分支名称 | 说明 | 推荐场景 |
|----------|------|----------|
| `master` | 主开发分支 | 最新功能开发、贡献代码 |
| `OpenHarmony-4.1-Release` | 4.1发布分支 | 生产环境、稳定开发 |
| `OpenHarmony-4.0-Release` | 4.0发布分支 | 生产环境、稳定开发 |
| `OpenHarmony-3.2-Release` | 3.2发布分支 | 维护旧版本 |

## 常用标签

| 标签名称 | 版本类型 |
|----------|----------|
| `OpenHarmony-v4.1-Release` | 正式发布版 |
| `OpenHarmony-v4.0.2-Release` | 补丁版本 |
| `OpenHarmony-v4.0.1-Release` | 补丁版本 |
| `OpenHarmony-v4.0-Release` | 正式发布版 |
| `OpenHarmony-v3.2.4-Release` | LTS补丁版本 |

## 切换分支/标签

### 切换到发布分支

```bash
cd openharmony
repo init -b OpenHarmony-4.1-Release
repo sync -c
```

### 切换到特定标签

```bash
cd openharmony
repo init -b refs/tags/OpenHarmony-v4.1-Release
repo sync -c
```

### 查看可用分支和标签

```bash
cd .repo/manifests
git branch -a
git tag
```

## 版本选择建议

1. **新项目开发**: 使用最新的Release分支（如OpenHarmony-4.1-Release）
2. **生产环境**: 使用稳定标签（如OpenHarmony-v4.1-Release）
3. **贡献代码**: 使用master分支
4. **维护旧项目**: 使用对应的Release分支
