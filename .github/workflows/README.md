# Flutter CI/CD 配置说明

## 📁 文件结构

```
.github/
└── workflows/
    ├── flutter_ci.yml    # 主 CI/CD 配置文件
    └── README.md         # 本说明文档
```

## 🚀 功能

这个 CI/CD 配置会自动执行：

| 任务 | 触发条件 | 说明 |
|------|----------|------|
| 📊 代码分析 | push / PR | `flutter analyze` + `dart format` |
| 🧪 单元测试 | push / PR | `flutter test` + 覆盖率报告 |
| 🤖 Android 构建 | push 到主分支 | APK + App Bundle |
| 🍎 iOS 构建 | push 到主分支 | iOS Release 包 |
| 🚀 自动发布 | 打 tag (v*) | 创建 GitHub Release 并上传 APK |

## ⚙️ 配置步骤

### 1. 复制文件到你的项目

```bash
# 在你的 Flutter 项目根目录
mkdir -p .github/workflows
cp /path/to/flutter_ci.yml .github/workflows/
```

### 2. 配置 GitHub Secrets (可选)

如果需要签名发布，在 GitHub 仓库设置中添加以下 secrets：

**Android 签名:**
- `ANDROID_KEYSTORE_BASE64` - keystore 文件 (base64 编码)
- `ANDROID_STORE_PASSWORD` - ystore 密码
- `ANDROID_KEY_PASSWORD` - 密钥密码
- `ANDROID_KEY_ALIAS` - 密钥别名

**iOS 签名:**
- `IOS_CERTIFICATES_P12` - 证书文件 (base64)
- `IOS_CERTIFICATES_PASSWORD` - 证书密码
- `IOS_PROVISIONING_PROFILE` - 描述文件 (base64)

### 3. 调整 Flutter 版本

在 `flutter_ci.yml` 中修改：
```yaml
flutter-version: '3.x'  # 改成你项目使用的版本
channel: 'stable'        # stable / beta / dev / master
```

### 4. 提交并推送

```bash
git add .github/workflows/
git commit -m "Add CI/CD workflow"
git push
```

## 📝 使用示例

### 触发构建
- 推送到 `main` / `master` / `develop` 分支 → 自动构建
- 创建 Pull Request → 自动检查
- 创建 tag (如 `v1.0.0`) → 自动发布 Release

### 查看构建状态
- GitHub 仓库 → Actions 标签页
- 可以看到每次提交的构建历史

### 下载构建产物
- 进入任意一次 workflow run
- 在页面底部找到 "Artifacts"
- 下载 APK / AAB / iOS 包

## 🔧 自定义

### 只构建 Android
注释掉 `build-ios` job 即可。

### 添加更多测试
在 `test` job 中添加：
```yaml
- name: Run integration tests
  run: flutter test integration_test/
```

### 发布到 Google Play
添加步骤：
```yaml
- name: Publish to Google Play
  uses: r0adkll/upload-google-play@v1
  with:
    serviceAccountJsonPlainText: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT }}
    packageName: com.example.app
    releaseFiles: build/app/outputs/bundle/release/app-release.aab
    track: internal
```

### 发布到 TestFlight
需要配置 iOS 签名后，添加：
```yaml
- name: Upload to TestFlight
  run: xcrun altool --upload-app --type ios -f build/ios/iphoneos/Runner.app --apiKey ${{ secrets.APP_STORE_CONNECT_API_KEY }}
```

## ❓ 常见问题

**Q: 构建太慢了怎么办？**
A: 启用缓存（已配置），或者减少不必要的步骤。

**Q: 如何跳过 CI？**
A: 在 commit message 中添加 `[skip ci]`。

**Q: 构建失败了怎么办？**
A: 查看 Actions 日志，通常会提示具体错误。

---

有问题随时问满姐！🦎
