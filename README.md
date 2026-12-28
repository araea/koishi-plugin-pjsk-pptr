# Project SEKAI 表情包

Koishi 插件：用 Project SEKAI 角色立绘生成可微调的自定义表情包

[![GitHub](https://img.shields.io/badge/GitHub-araea%2Fkoishi--plugin--pjsk--pptr-181717?logo=github&logoColor=white)](https://github.com/araea/koishi-plugin-pjsk-pptr)
[![npm](https://img.shields.io/npm/v/koishi-plugin-pjsk-pptr?logo=npm&logoColor=white&color=CB3837)](https://www.npmjs.com/package/koishi-plugin-pjsk-pptr)

## 安装

```sh
npm i koishi-plugin-pjsk-pptr
```

需要 `puppeteer` 与 `database` 服务，并在本机安装可被 `puppeteer` 调用的 Chromium。

## 使用

`pjsk.绘制 <文本>` 绘制表情包，`/` 表示换行；`pjsk.调整` 查看微调指令。

[指令与选项](docs/commands.md) · [配置项](docs/config.md) · [MIT](LICENSE-MIT) / [Apache-2.0](LICENSE-APACHE)
