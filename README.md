# Pegboard · Windows x64

这里仅提供发行版。需要 WebView2。日常更新请用“设置 › 通用 › 检查更新”。

首次下载须通过独立可信渠道核对程序指纹与签名。校验和只能检查传输完整性。

## 资产（0.1.3 起）

| 资产 | 用途 |
| --- | --- |
| Pegboard.exe / Pegboard.exe.sig | 应用内更新通道使用的裸程序；也可直接运行（原单文件形态） |
| Pegboard-<版本>-setup.exe / .sig | 安装版：按用户安装，含开始菜单快捷方式与卸载器，不要求管理员权限 |
| Pegboard-<版本>-portable.zip / .sig | 绿色便携版：解压到任意可写目录即用 |
| SHA256SUMS.txt | 覆盖以上六件（程序与签名）的 SHA-256 清单 |

两种形态共用同一数据目录（%LOCALAPPDATA%\app.pegboard.workbench），卸载不删除数据；应用内升级继续替换 Pegboard.exe。

## 核验

每件程序另有 ECDSA P-256 / SHA-256 分离签名（64 字节 P1363）。签名覆盖五行 UTF-8 文本（LF 换行）：`Pegboard/1`、`windows-x86_64`、构建形态（`normal` / `installer` / `portable`）、不带 v 的版本号、该件的小写 SHA-256。校验和见 SHA256SUMS.txt。

## 授权

启动需要本机授权：首次启动在门禁页复制本机机器码，联系签发方获取 license.json 与 license-revocations.json 两份文件，用门禁页的「导入授权文件」导入；导入内容按同一套离线验签规则核验通过后才写入本机。更换系统或主板后机器码变化，需按支持政策重新签发。

第三方许可与声明：[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)，程序内“设置 › 关于 › 第三方声明”亦内置同一内容。业务插件独立发行。
