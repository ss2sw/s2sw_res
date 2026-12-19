# s2sw_res

MolingAssistant 客户端资源仓库。

- `images/`：客户端图像模板
- `language/`：语言包
- `tesseract/`：OCR 运行库和语言数据
- `resources.json`：由 `MolingAssistant` 仓库的 `publish_resources.ps1` 自动生成，不要手改
- `update/`：客户端程序更新包（`moling-<ver>.zip` + `update.json`）
  - 客户端更新地址：<https://raw.githubusercontent.com/ss2sw/s2sw_res/main/update>
  - 每次发布客户端时把 `release/moling-<ver>.zip` 和 `release/update.json` 放到 `update/` 并提交
  - 只保留最近版本即可，旧版本可删除

发布时在 MolingAssistant 仓库执行：

```powershell
.\publish_resources.ps1
# 或随客户端版本一起：
.\publish.ps1 -Version 1.0.4.0 -Notes "..." -PublishResources
```

脚本会同步资源、push `main`、创建 tag `res-<version>`，并把 `resources.json` 里的包地址指向该 tag。
