# FIS-PLUS解决方案

Welcome to the fis-plus wiki!

<div class="<#class-warning#>">
FIS-PLUS 是基于 FIS，应用于后端是 PHP，模板是 Smarty 的场景。现在被大多数百度产品使用。
</div>

---
fis-plus@0.8.2
- `fisp install` 调整为 `fisp init`
- `fisp install` 被调整用作组件支持，可以方便安装组件
- 支持 `node v0.12.0`

---

## feature

- 扩展自 [fis](https://github.com/fex-team/fis)，包含 fis 的所有提供功能以及 fis 的[插件](https://www.npmjs.com/search?q=fis)都可使用
- Smarty 模板压缩
- XSS 自动转义
- 内置 [less 解析插件](https://www.npmjs.com/package/fis-parser-less)，使用 less 无需任何设置
- 内置 [baiduTemplate 解析插件](https://www.npmjs.com/package/fis-parser-bdtmpl)
- 指定 [目录规范](dev-directory-structure)，建议遵循此目录规范；
- 内置脚手架，执行 `fisp init -h` 命令可查看详细信息
- 内置 `.po` 文件解析成 `.json` 的[插件](https://github.com/xiangshouding/fis-parser-po)，方便国际化支持
- 本地环境模拟套件，使用命令 `fisp server init` 安装，提供 Smarty 模板的解析，[数据模拟](test-data)，以及 [URL 转发功能](test-rewrite)；
- [components](https://github.com/fis-components) 支持
    - [fis-preprocessor-components](https://github.com/fex-team/fis-preprocessor-components)
    - [fis-command-install](https://github.com/fex-team/fis-command-install)

### ~

[![asciicast](https://asciinema.org/a/20975.png)](https://asciinema.org/a/20975)