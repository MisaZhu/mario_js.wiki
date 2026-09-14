# Mario VM Wiki

Welcome to the **Mario VM** documentation — a tiny, dependency-free bytecode virtual machine in pure C, bundled with a complete ES6+ JavaScript frontend.

欢迎来到 **Mario VM** 文档 —— 一个用纯 C 编写、极小且无第三方依赖的字节码虚拟机，并附带完整的 ES6+ JavaScript 前端。

This Wiki is available in both **English** and **中文**. Pick a language below. 本 Wiki 提供**英文**与**中文**两个版本，请在下方选择语言。

---

## 📖 English

A step-by-step guide from the overall design down to the bytecode instructions, compiler, and VM internals. Each chapter builds on the previous one.

| Chapter | Title | Summary |
| --- | --- | --- |
| 1 | [Project Overview and Architecture](01-overview) | What the project is, its modules, and a script's path from text to execution |
| 2 | [Quick Start: Build and Run](02-quickstart) | How to build `mario`, run `.js`, and dump bytecode |
| 3 | [Bytecode Instruction Set in Detail](03-bytecode) | The 32-bit encoding, the string table, and every instruction's stack behavior |
| 4 | [The Lexer](04-lexer) | How source becomes tokens; basic and JS-extended lexing |
| 5 | [The Compiler (Recursive-Descent Parsing)](05-compiler) | Expression precedence, statement compilation, control-flow jumps |
| 6 | [The VM Execution Engine](06-vm) | The `vm_run` loop, the dispatch table, the operand and scope stacks |
| 7 | [Object Model and Scopes](07-object-model) | `var_t`/`node_t`, the prototype chain, classes, closures |
| 8 | [Memory Management and Garbage Collection](08-gc) | The hybrid refcount + mark-sweep GC and the variable buffer pool |
| 9 | [Native Extensions and Built-in Classes](09-natives) | Registering native functions/classes in C; argument passing |
| 10 | [Bytecode Files and the Toolchain](10-mbc-and-tools) | The `.mbc` format, the dump tool, embedding into your own program |
| 11 | [ES6+ Language Feature Support](11-es6-support) | The full feature matrix, built-in objects, and known limitations |

---

## 📖 中文

一套从整体设计讲到字节码指令、编译器与虚拟机内部实现的入门文档，每一章都建立在前一章之上。

| 章节 | 标题 | 内容简介 |
| --- | --- | --- |
| 第 1 章 | [项目概览与整体架构](01-overview.zh) | 项目是什么、由哪些模块组成、脚本从文本到执行经历了什么 |
| 第 2 章 | [快速开始：构建与运行](02-quickstart.zh) | 如何编译出 `mario`、运行 `.js`、dump 字节码 |
| 第 3 章 | [字节码指令集详解](03-bytecode.zh) | 32 位指令编码、字符串表、全部指令的含义与栈行为 |
| 第 4 章 | [词法分析器](04-lexer.zh) | 源码如何被切分成 token，基础词法与 JS 扩展词法 |
| 第 5 章 | [编译器（递归下降解析）](05-compiler.zh) | 表达式优先级、语句编译、控制流如何生成跳转 |
| 第 6 章 | [虚拟机执行引擎](06-vm.zh) | `vm_run` 主循环、指令分发表、栈与作用域栈的协作 |
| 第 7 章 | [对象模型与作用域](07-object-model.zh) | `var_t`/`node_t`、原型链、类与继承、闭包 |
| 第 8 章 | [内存管理与垃圾回收](08-gc.zh) | 引用计数 + 标记清除的混合 GC、变量缓冲池 |
| 第 9 章 | [Native 扩展与内建类](09-natives.zh) | 如何用 C 注册原生函数/类，参数如何传递 |
| 第 10 章 | [字节码文件与工具链](10-mbc-and-tools.zh) | `.mbc` 预编译文件格式、dump 工具、嵌入到你自己的程序 |
| 第 11 章 | [ES6+ 语言特性支持](11-es6-support.zh) | 完整特性矩阵、内建对象与已知限制 |

---

## Quick start / 快速开始

```bash
make                              # build → 编译出 build/mario
./build/mario test/js/es6_full.js # run the ES6+ suite → 运行 ES6+ 测试套件
# === es6_full.js: 854 passed, 0 failed ===
```

Source repository / 源码仓库: **[https://github.com/MisaZhu/mario_js](https://github.com/MisaZhu/mario_js)**
