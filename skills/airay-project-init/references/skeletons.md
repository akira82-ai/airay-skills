# 目录骨架

规范层每个项目一样；代码层按技术栈的惯例命名；过程产物不进仓库；用不到的目录不建。

## 规范层（所有项目）

```
项目名/
├── AGENTS.md                         规范：流程和口令，开头一行版本号
├── README.md                         对外说明：只写已实现的功能
├── .gitignore                        排除产物目录
└── docs/                             文档区，文件带版本号
    ├── README.md                     文档清单，文件名固定
    ├── project-brief-v1.0.0.md       项目档案：是什么、给谁、边界、资料在哪
    ├── product-requirements-v1.0.0.md  产品行为和验收要求
    ├── development-reference-v1.0.0.md 技术方案、版本号规则、验证记录
    ├── plans/                        实施方案，一个待办一个文件
    └── archive/                      旧版本
```

有界面的项目再加 `prototypes/`（原型，带版本号，固定三段式）。有素材的项目加 `assets/`。

## 代码层（按项目类型）

| 序号 | 项目类型 | 识别特征 | 代码层目录 | 构建 | 测试 | 版本号位置 | 发布 |
|---|---|---|---|---|---|---|---|
| 1 | macOS 应用 | Package.swift 且产物是 .app，或 Xcode 工程 | `Sources/<应用>`、`Sources/<核心库>`、`Tests/`、`Scripts/`（打包、更新脚本）、`Vendor/` | swift build；打包走 Scripts/ 里的脚本 | swift test | README 的版本行，加打包脚本里的 CFBundleShortVersionString | 手工 Release：DMG、ZIP、SHA256SUMS.txt；有自动更新再加签名的 appcast.xml |
| 2 | Web 前端 | package.json，依赖里有 vite、next、astro、webpack 之类 | `src/`、`public/`、`tests/` | npm run build | npm test、npm run lint | package.json 的 version | 静态站点部署；要不要发 Release 由用户定 |
| 3 | 后端服务 | package.json（express、koa、fastify、nest）、pyproject.toml、go.mod、Cargo.toml、pom.xml、build.gradle | `src/` 或包名目录、`tests/`、有数据库时加 `migrations/` | 按技术栈 | 按技术栈 | 清单文件里的 version | 部署方式由用户定 |
| 4 | 命令行工具 | 以上任意一种，且产物是命令行可执行文件：有 bin 字段、[project.scripts]、cmd/、main.swift | `src/` 或包名目录、`tests/`、`completions/` | 按技术栈 | 按技术栈 | 清单文件里的 version | GitHub Release 附二进制 |

## 过程产物目录（不进仓库）

按项目类型只建用得到的，并写进 .gitignore：

| 序号 | 目录 | 放什么 |
|---|---|---|
| 1 | .build/ | Swift Package 的构建产物 |
| 2 | dist/、build/ | 前端和通用的构建产物 |
| 3 | outputs/ | 中间文件和一次性输出 |
| 4 | node_modules/、__pycache__/、.venv/ | 依赖和缓存 |

## 空项目怎么建

1. 先建规范层，文件从 templates/ 生成，文件名带 `-v1.0.0`。
2. 按项目类型建代码层目录；有现成的官方脚手架时用脚手架，再用本文件的目录名核对一遍。
3. 代码层只建目录和最小的入口文件，不写业务代码。

## 已有项目怎么对

1. 列出现有的顶层目录，和上表对照。
2. 规范层缺什么补什么；已有的文件合并、不覆盖。
3. 代码层目录名和技术栈惯例不一致时，只在汇报里指出，不改名；要改就走待办。
