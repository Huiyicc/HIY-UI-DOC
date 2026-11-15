---
title: 易语言绑定
---

# 易语言绑定

在易语言中调用 `hiyui-c.dll`。有两个模块可选：

| 模块 | 位置 | 写法 |
| --- | --- | --- |
| `hiyui-ecom.ec` | `binding/e/ecom/ec` | 面向对象，组件是类，文本自动转码。推荐使用 |
| `hiyui-c.ec` | `binding/e/dll/ec` | 与 C 函数一一对应，由脚本生成 |

`hiyui-ecom.ec` 基于 `hiyui-c.ec`，使用前者时两个模块都要准备。

## 准备

| 需要 | 说明 |
| --- | --- |
| x86 的 `hiyui-c.dll` | 用 `HIYUI_BUILD_C_BINDING=ON` 以 32 位构建，放在 exe 同目录 |
| TextECode | 把文本工程还原为 `.ec`、`.e` 文件 |
| 支持库 | 系统核心支持库、扩展功能支持库一、特殊功能支持库 |

还原模块：

```text
cd binding/e/dll/ec
TextECode.exe restore hiyui-c.ec.eproject hiyui-c.ec

cd binding/e/ecom/ec
TextECode.exe restore hiyui-ecom.ec.eproject hiyui-ecom.ec
```

还原时出现 `预编译代码 ... 失败` 警告，说明源码有问题，不能忽略。IDE 报“模块未找到”时，把 `.ec` 复制到工程目录，并把 `.eproject` 中的 `Path` 改为文件名。

## 面向对象模块

| 项目 | 规则 |
| --- | --- |
| 组件类 | `<组件>_HIY`，例如 `按钮_HIY` |
| 创建 | `创建`（全默认）、`创建文本`、`创建图标`、`创建布局` 等，不需要填结构体 |
| 文本 | 直接传易语言文本，类内部完成 GBK 与 UTF-8 转换 |
| 事件 | `绑定点击` 等方法，回调写 `到数值(&子程序)`；回调内用 `事件_取触发组件` 等访问事件 |
| 组件生命周期 | 组件随父容器销毁；主动删除调用 `销毁()` |
| 拥有资源的对象 | 窗口、引用、状态、样式覆盖、图片缓冲、XML、HTML 等，变量销毁时自动释放，也可调用 `销毁` |
| 工作流 | `流容器_HIY.创建` 后加端口与执行事件，再 `挂载(画布)`，挂载后本对象即容器组件；回调内用 `工作流_输入整数`、`工作流_写输出整数` 等读写流值 |
| 三态布尔 | 用 `辅助.三态值`；`#HIYUI_BOOL_FALSE` 是 `-1`，不是 `0` |
| 域函数 | 带域前缀，例如 `应用_运行`、`主题_`、`多语言_` |

类未覆盖的功能可以直接调用 `hiyui-c.ec` 的命令。

## 直绑模块

| 项目 | 规则 |
| --- | --- |
| 文本 | DLL 使用 UTF-8。传入前调用 `编码_gb2312到utf8()`，显示返回值前调用 `编码_utf8到gb2312()` |
| 属性结构体 | 全默认时用原命令传 `0`；需要设置字段时用带 `_p` 后缀的命令，传属性变量 |
| 结构体指针 | 不能用 `取指针地址(变量)` 传入，易语言的结构体内存布局与 C 不同 |
| 结构体数组 | 参数声明为数组时直接传数组变量；“扁平数组首地址”参数用 `申请内存` + `写到内存` 手工构建 |
| `_pad` 成员 | 对齐填充，不能删除或改名 |
| 回调 | 参数为整数型，写 `到数值(&子程序)`；传 `0` 表示不设置。签名见 `binding/e/dll/ec/回调参考.md` |
| 按值传的结构体参数 | 已展开为 `参数名_字段名` |
| 按值返回的结构体 | 8 字节的返回长整数型（低 32 位为第一个字段）；其他通过第一个参数 `返回值` 传出 |

结构体的内存布局和手工构建方法见 `binding/e/dll/layout_check/易语言内存结构与编写注意事项.md`。

### 不能使用的命令

cdecl 回调（如 `hiyui_anim_exec_fn`）无法用易语言子程序实现，相关命令未生成，见 `binding/e/dll/ec/未生成命令.md`。动画可改用 `hiyui_anim_start_to`。

### 原生 LVGL

`lv_` 开头的命令直接调用 DLL 中的 LVGL 函数，见 [原生 LVGL 互操作](/languages/native-lvgl)。

## 组件画廊

| 工程 | 位置 | 基于 |
| --- | --- | --- |
| 面向对象版 | `binding/e/ecom/demo` | `hiyui-ecom.ec` |
| 直绑版 | `binding/e/dll/demo` | `hiyui-c.ec` |

两个画廊都包含 8 组 55 个组件页，与 C 画廊一一对应。还原并运行：

```text
TextECode.exe restore 画廊.eproject 画廊.e
```

用易语言打开 `画廊.e`，静态编译后把 x86 的 `hiyui-c.dll` 放在 exe 同目录。面向对象版还需要从 `binding/e/dll/demo/` 复制 `res/`、`xml/` 目录。

## 限制

- 只支持 32 位。
- 64 位整数在易语言中以双精度保存，超过 2^53 会丢失精度。
- 画廊中未接入语言包、视频页，以及部分高级功能，各 demo 的 README 列出了具体项目。

## 重新生成直绑模块

```bash
py scripts/export.py e
```

`binding/e/dll/ec` 下的 `src/`、`README.md`、`未生成命令.md`、`回调参考.md` 都由脚本生成，不要手动修改。

## 相关页面

- [C 绑定](/languages/c)
- [原生 LVGL 互操作](/languages/native-lvgl)
- [C API 参考](/bindings/c/)
