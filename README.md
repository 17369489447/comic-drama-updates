# 漫剧生产中台

软件内更新通道。这里只放**安装包和更新清单**，程序源码不公开。

## 怎么更新

装好「漫剧生产中台」以后，在软件里点「检查更新」即可；也可手动下载最新 Release 里的
`comic-drama-pipeline-<版本>-win-x64.zip` 覆盖安装（数据目录 `%LOCALAPPDATA%\ComicDramaPipeline` 不受影响）。

## 更新清单

客户端读取：
`https://github.com/17369489447/comic-drama-updates/releases/latest/download/manifest.json`

```json
{
  "version": "2.0.0",
  "files": { "win-x64": { "url": "...", "sha256": "...", "bytes": 0 } }
}
```

## 2.0.0

- 首个对外分发版本：WebView2 外壳 + 托盘 + 单实例
- 引擎默认走积分池 DeepSeek v4.1 flash，推理等级默认高
- 数据目录独立，升级不动已有项目与素材
