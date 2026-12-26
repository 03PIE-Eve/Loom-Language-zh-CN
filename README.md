# 简体中文语言包

为工作台、扩展管理和运行日志提供简体中文文案。译文覆盖工作台 2.2.7 的宿主诊断、应用文件夹和组合管理入口，并覆盖 Ela 2.2.10 的图标排列和安装目录菜单，包括源码版的实例重建、失败重试和操作取消。实际可见的菜单由所安装的宿主和插件决定。

## 安装和启用

1. 在工作台扩展区选择 **从 GitHub 安装扩展**，输入 `https://github.com/03PIE-Eve/Loom-Language-zh-CN` 并确认安装。也可以用本地 `.pluginpkg` 文件安装。
2. 打开 **简体中文语言包** 的详情，打开启用开关。
3. 重启工作台。若要恢复英文，在语言包详情中关闭启用开关，再重启工作台。

翻译在桌面加载时生效。桌面加载前的启动诊断及各扩展自带的名称、说明和文档沿用其原文。

## 构建

使用 CMake 3.21 或更新版本、Ninja 及已安装的 PluginRuntime SDK。在本项目目录运行下列 PowerShell 命令，将 SDK 路径替换为实际安装目录。打包只需 SDK 的 CMake 脚本。

```powershell
$env:PLUGIN_RUNTIME_WORKBENCH_SDK = 'D:/SDK/PluginRuntime'
cmake --preset release
cmake --build --preset release
```

安装包输出到 `build/release/dist/`，内含译文、扩展元数据、图标和说明文档。

## GitHub 发布

请用正式 SDK `sdk-v2.2.0` 构建 1.0.5。发布之前核对 `plugin-release.json` 中的 `workbenchVersion` 为 `2.2.0`、`workbenchContract` 为 `9`、`platform` 为 `any`，且归档摘要一致。1.0.3 的发行描述为契约 7，在契约 9 的工作台上请选本地导入。语言资源包本身不含原生模块。

使用与 `package.json` 中版本一致的标签，例如 `v1.0.5`。发布时附上 `build/release/dist/` 中的 `.pluginpkg` 和 `plugin-release.json`，保留生成的文件名。发布清单记录安装包摘要及 SDK 兼容版本，语言包的架构字段为 `any`。

## 维护译文

`package.json` 的 `translations` 为每份译文声明目标模块 ID 和文件。修改译文时，按目标模块查找默认文案，并在相应文件中使用同一个消息 ID。保留原消息的格式参数和菜单助记键。缺少译文的消息回退到所属模块的默认英文。

### 品牌与格式参数

译文按消息所属模块维护。用户可见的产品名由宿主提供，翻译运行时消息时应保留英文模板中的参数，包括版本和账号。安装包描述和扩展内说明统一使用“工作台”。将产品名直接写入所有运行时译文会导致本地换标后中英文显示不一致。使用参数会要求中英文资源一起验证，首版组合验收须包含登录、切换账号、重启和更新复核。

桌面消息以本版默认文案为准。扩展服务按包描述动态读取的 `metadata.name`、`metadata.description` 和 `metadata.category.Desktop` 另行保留，分别用于扩展的名称、说明和类别。

## 许可

本项目的译文与打包源代码采用 [MIT 许可证](LICENSE)，安装包随附许可文本。
