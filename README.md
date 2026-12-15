# 抖音喜欢 for YoDX

用 YoDX 的本机专用浏览器导入自己喜欢的抖音短视频和图集。

## 安装与使用

1. 使用支持此来源的新版 YoDX 桌面端，打开「插件 → 插件市场」，查找 `song367.douyin`，核对发布者 Song367 后安装。旧版请先更新桌面端。
2. 进入插件详情，在本机专用浏览器自行登录抖音，完成必要的验证。连接后选择「立即同步」，把喜欢的作品导入资料库。
3. 在「已安装」里管理或停用插件。停用后保留已经导入的资料。

也可以从 [GitHub Releases](https://github.com/Song367/yodx-douyin/releases/latest) 下载 `yodx-source.json`，在 YoDX 中选择「本地安装」，通过独立可信渠道核对 Ed25519 公钥指纹。

```text
5e1f42d8b48c5c12b1c51ac02cf97a32b788d81d9847065196fcc715d85e8b95
```

## 权限和范围

此插件只声明连接和导入权限。两个抖音插件共享本机登录和媒体权限，每个插件独立设置同步及分析。重复作品只入库一次。断开登录或撤销本机权限会影响两个插件。收藏仅导入作品，不创建收藏夹分组。

新版 YoDX 可以在本机按计划运行，连接后默认每天同步最新 5 条并分析新增内容，分析消耗积分。请核对设置。停用或卸载插件会停止该插件的新计划并保留资料。

## 开发

使用 Node.js 22，运行测试和验证已下载的附件。

```sh
node --test build.test.mjs
node build.mjs verify yodx-source.json 5e1f42d8b48c5c12b1c51ac02cf97a32b788d81d9847065196fcc715d85e8b95
```

使用自己的 Ed25519 PKCS#8 私钥构建本地测试包。输出路径必须尚不存在。自签包的公钥指纹不同，无法替代正式包。

```sh
node build.mjs build /absolute/path/outside/repository/private.pem test-source.json
```

请勿提交私钥、登录信息或浏览器数据。修改版本时请同步更新清单并重新签名。

## License

[Apache-2.0](LICENSE). Build tooling adapted from [yodx-youtube](https://github.com/Song367/yodx-youtube) by Song367 and contributors.
