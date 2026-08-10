# SPL 助手

给项目负责人、项目经理用的项目管理桌面工具，运行在 **Windows 10 / 11（64 位）**。

把 Redmine 上的项目和缺陷同步到本地，一个界面看清项目状况，顺手生成日报周报并发出去。数据都存在自己电脑上。

**[⬇ 下载最新版本](https://github.com/shixian64/SPL-Releases/releases/latest)** · [💬 反馈问题](https://github.com/shixian64/SPL-Releases/issues)

## 两份文档，看哪一份

| 文档 | 讲什么 | 什么时候看 |
| --- | --- | --- |
| [📖 使用说明](https://github.com/shixian64/SPL-Releases/blob/main/docs/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md) | 下载安装、首次配置、日常怎么用、出问题怎么办 | 刚拿到软件先看这份 |
| [📘 功能详解](https://github.com/shixian64/SPL-Releases/blob/main/docs/%E5%8A%9F%E8%83%BD%E8%AF%A6%E8%A7%A3.md) | 每个页面每个按钮具体怎么操作，项目计划怎么一步步推进 | 用到某个功能时查对应章节 |

## 怎么安装

1. 打开 [Latest Release](https://github.com/shixian64/SPL-Releases/releases/latest)
2. 下载名字长这样的文件：`SPL-Assistant-Setup-X.Y.Z.exe`
3. 双击安装，一路下一步
4. 打开软件，填 Redmine 地址和 API Key，导入自己的项目

页面上的 `.blockmap` 和 `latest.yml` 是软件自动更新时用的，不用手动下载。`Source code` 压缩包是 GitHub 自动生成的，也不是安装包。

第一次配置、各页面怎么用、常见问题，都在[使用说明](https://github.com/shixian64/SPL-Releases/blob/main/docs/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)里；具体操作步骤看[功能详解](https://github.com/shixian64/SPL-Releases/blob/main/docs/%E5%8A%9F%E8%83%BD%E8%AF%A6%E8%A7%A3.md)。

## 装的时候提示"未知发布者"？

正常的。目前安装包还没有买 Windows 代码签名证书，所以 Windows 或 SmartScreen 会提示一下，不代表文件有问题。

确认是从本仓库的正式 Release 页面下载的，就可以继续安装。从群聊、网盘、别人转发拿到的安装包，请不要直接装。

## 自动更新

软件会自动检查新版本，但**不会偷偷安装**：发现新版本后要你点确认才下载，下载完再点一次才重启安装。

## 遇到问题

到 [Issues](https://github.com/shixian64/SPL-Releases/issues) 提，带上软件版本、Windows 版本、操作步骤和错误信息。

⚠️ 这是公开仓库，提交前请删掉 API Key、Token、密码和授权码、内部网址、客户信息和未脱敏的项目内容。

## 关于本仓库

本仓库只放 SPL 助手的 Windows 安装包、自动更新文件和用户文档，不包含软件源码。
