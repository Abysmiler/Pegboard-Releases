# Pegboard · Windows x64

Pegboard 是一个个人工作台。这里只提供安装文件，运行需要 WebView2（Windows 11 自带）。

## 下载哪个

在 [Releases](https://github.com/Abysmiler/Pegboard-Releases/releases) 里选一个版本：

| 文件 | 适合 |
| --- | --- |
| `Pegboard-<版本>-setup.exe` | 安装版，推荐。按用户安装，不需要管理员权限，带开始菜单快捷方式和卸载程序 |
| `Pegboard-<版本>-portable.zip` | 绿色便携版。解压到任意可写目录，运行 `app\Pegboard.exe` |
| `Pegboard.exe` | 供应用内更新使用，一般不用单独下载 |

标着 Pre-release 的四段版本（如 0.1.4.5）是预发行版，三段版本（如 0.1.4）是稳定版。

**0.1.4 及更早的版本、以及 0.1.4.1，启动时需要授权文件；0.1.4.2 起不再需要。**

## 更新

0.1.4.3 起，在“设置 › 更新”里点“检查更新”。默认只检查稳定版，打开“接收预发行版本”后也会检查预发行版。

- 从 0.1.4 或更早的安装版换到 0.1.4.1 及以后的版本：请先卸载旧版，再安装新版。旧数据会保留在原处，但不会自动迁移。
- 0.1.4.4 已撤回，它无法在线升级。装过它的电脑请手动下载更新的版本安装一次。

## 数据在哪里

0.1.4.1 起，安装版和便携版都把程序放在 `app\`，数据放在旁边的 `data\`，两者互不共用。卸载不会删除 `data\`。

0.1.4 及更早的版本把数据放在 `%LOCALAPPDATA%\app.pegboard.workbench`。

## 核验文件

`SHA256SUMS.txt` 列出其他六个文件的 SHA-256，用来检查下载是否完整：

```powershell
Get-FileHash -Algorithm SHA256 .\Pegboard-<版本>-setup.exe
```

每个程序另有一个 `.sig` 签名文件（ECDSA P-256 / SHA-256，64 字节 P1363 格式）。应用内更新会自动验证签名。签名内容是下面五行 UTF-8 文本，每行以 LF 结尾：

1. `Pegboard/1`
2. `windows-x86_64`
3. 类型：`Pegboard.exe` 为 `normal`，安装版为 `installer`，便携版为 `portable`
4. 不带 `v` 的版本号
5. 该文件的 SHA-256（小写）

## 许可

第三方许可与声明见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)，程序内也可以在“设置”里查看。插件单独发行。
