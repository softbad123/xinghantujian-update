# 星汉图鉴 · 官方更新通道

本仓库发布星汉图鉴的程序安装包与更新清单，不包含解包数据或用户数据。

## 当前版本

- 显示版本：`2.2.2612191`（2026-12-20）
- 版本说明：https://github.com/softbad123/xinghantujian-update/releases/tag/v2.2.2612191
- 更新清单（始终指向最新版）：https://github.com/softbad123/xinghantujian-update/releases/latest/download/update.json
- 本版安装包：https://github.com/softbad123/xinghantujian-update/releases/download/v2.2.2612191/XingHanTuJian_Setup_v2.2.2612191.exe
- 安装包大小：273,755,112 字节
- 安装包 SHA-256：`ebb475e7469bc2d1263795d39ebbfcf56882fa8081d970c8f939be12f40ba878`

修复陌生活动解析时遗漏任务与规则读取证据、奖励数量误判及分组夺宝归属错误；统一前后台复核，保留分片研究上下文，减少重复读取。

## 自动更新

自 `2.2.20261102` 起，程序默认读取本仓库的 `latest/download/update.json`，普通用户无需填写更新源地址。可在「设置 · 软件更新」中关闭自动检查或自动安装。

本版显示版本为 `2.2.2612191`，更新排序版本为 `2.3.2612192`；程序按更新排序字段识别新版本，不按显示版本的位数判断。

`2.2.20261101` 及更早版本需要先手动下载安装一次，此后可使用自动更新。普通升级请安装到原目录，并保留自己的配置、素材和导出文件。

安装前会核对清单中的包大小与 SHA-256；校验不通过时停止更新。
