# 无界个人上传库

这里保存用户通过《无界终端》导入或上传的个人资源、原始文件和个人修改版。默认保留原始文件，不擅自覆盖或改写用户内容。

## 目录约定

- `presets/`：SillyTavern 预设及其个人修改版。
- `character-cards/`：角色卡（JSON、PNG 等原始格式）。
- `scripts/`：插件脚本与扩展文件（JS、MJS、CSS、JSON）；仅作为资源存储，不自动执行。
- `worldbooks/`：世界书及条目集合。
- `other-resources/`：暂不属于以上类别的资源。
- `manifest/`：资源清单、来源、版本、校验信息和导入备注。

资源按原始格式保存；需要转换或整理时另存副本，不覆盖原件。文件名尽量保留来源名称，并在清单中记录来源、上传日期、版本和修改关系。

## 资源安全与权限

- 本仓库为私有仓库，只有获得仓库授权的账号可以读取和写入。
- 插件写入必须使用用户自己配置的 GitHub Token，且只授予本仓库所需的最小 Contents 权限。
- Token 不得写入仓库文件、README、资源元数据或插件源码。
- 正式发布资源应经过筛选后复制到[正式资源库](https://github.com/duya10086/u-assets-7f3c2)，不直接把个人上传内容当作正式发布。
- 研究分析和未发布技术草稿放在[草稿库](https://github.com/duya10086/unbound-drafts)，不混入本仓库。

## 相关仓库

- [正式资源库](https://github.com/duya10086/u-assets-7f3c2)
- [草稿库](https://github.com/duya10086/unbound-drafts)
- [插件代码库](https://github.com/duya10086/unbound-memory)