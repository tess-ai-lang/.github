<div align="center">

<img src="tess.png" width="120" alt="Tess logo">

# Tess AI Language

**An AI-first CLI programming language with zero-ambiguity syntax, fully static inference, AOT native execution, and structured diagnostics.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/tess-ai-lang/compiler/blob/main/LICENSE)
[![Rust 2021](https://img.shields.io/badge/rust-2021-orange?logo=rust&logoColor=white)](https://github.com/tess-ai-lang/compiler/tree/main/tessrc)
[![Backend](https://img.shields.io/badge/backend-MIR%20x86--64-blueviolet)](https://github.com/tess-ai-lang/compiler/tree/main/tessrc)
[![Self-hosting](https://img.shields.io/badge/milestone-M8%20self--hosting-brightgreen)](https://github.com/tess-ai-lang/compiler/tree/main/tessc)

**English** · [简体中文](#简体中文)

</div>

---

## About the Organization

`tess-ai-lang` develops **Tess** — a statically typed, ahead-of-time compiled language designed to be written, read, and repaired by AI agents as reliably as by humans — together with its compiler, toolchain, package registry, and standard network libraries.

Its grammar is deliberately explicit and locally decidable: braces instead of indentation semantics, mandatory semicolons, parenthesized conditions, no macros, no overloading, no implicit conversions, no inheritance, no truthiness, no `null`, no exceptions, and no implicit returns. Every expression is fully type-inferred at compile time; anything that cannot be decided is a compile error, never a silent fallback to a dynamic type.

### Repositories

| Repository | Description |
| --- | --- |
| [`compiler`](https://github.com/tess-ai-lang/compiler) | Core repository: Tess language, Rust reference compiler (`tessrc`), self-hosted compiler written in Tess (`tessc`), language specification, demo programs, and deployment assets. |
| [`tailor`](https://github.com/tess-ai-lang/tailor) | `tailor` CLI — package search, install, publish, and build driver for `.tlb` (Tess Library) packages. |
| [`tailor-server`](https://github.com/tess-ai-lang/tailor-server) | Registry server for `.tlb` packages: upload, query, download, and delete APIs with optional Bearer-token auth. |
| [`net`](https://github.com/tess-ai-lang/net) | `tess.net` — TCP/UDP sockets, DNS resolution, and socket options as an L2 plugin package with source. |
| [`http`](https://github.com/tess-ai-lang/http) | `tess.http` — HTTP/1.1 and HTTPS/TLS client, server helpers, and protocol encoding/decoding built on `tess.net`. |
| [`home`](https://github.com/tess-ai-lang/home) | Official website source for [tessc.org](https://tessc.org), built with Vue 3, Vite, and Markdown content. |
| [`.github`](https://github.com/tess-ai-lang/.github) | Organization profile and community configuration. |

---

## Language Highlights

- **Zero-ambiguity, AI-first grammar.** Every rule is local and mechanically decidable — explicit `{}` blocks, `;` termination, parenthesized conditions, and no automatic semicolon insertion. A single token sequence has exactly one legal parse.
- **Fully static type system.** Function bodies are entirely inferred, signatures and fields are explicit, generics are monomorphized, and `Option`/`Result` with `?` make every failure path visible. There is no dynamic escape hatch.
- **AOT native code generation.** The compiler lowers through a target-independent MIR to self-hosted x86-64 assembly, encodes it with a self-hosted assembler, and links it with the self-hosted `tessrc-link` against the Tess runtime. No LLVM, `clang`, `as`, `cc`, interpreter, or runtime JIT.
- **Self-hosting.** `tessc/` reimplements the compiler in Tess, builds native executables, and checks its own source with zero diagnostics — and must match the reference compiler on error code and line/column span.
- **Structured diagnostics.** Stable segmented codes (`E1xxx`–`E9xxx`, `R1xxx`, `R11xx`), 1-based line/column spans, deterministic ordering, and both human-readable and JSON Lines output with `code`, `severity`, `message`, `span`, `notes`, and `fixes`.
- **Complete CLI toolchain.** `check`, `build`, `run`, `test`, `fmt`, `doc`, and `dap` ship in one binary.
- **C ABI and plugins.** Stable C ABI shared libraries (`.dll`/`.so`/`.dylib`) with generated headers and `.tessabi.json` contracts, plus type-safe dynamic and static source plugins packaged as `.tlb` Tess Library archives.

### Language at a Glance

```tess
struct P {
    pub var x: Int,
}

impl P {
    fn bump(self: &var Self) -> Unit {
        self.x += 1;
        return;
    }
}

fn main() -> Unit {
    var p = P { x: 1 };
    p.bump();
    print(format("{}", p.x));
    return;
}
```

Explicit `return;`, mandatory semicolons, explicit parameter types, `&var Self` for in-place mutation, and no hidden control flow or implicit conversion.

### CLI at a Glance

| Command | Description |
| --- | --- |
| `tessrc check <file\|dir>` | Lexical, syntax, and semantic checking; `--diagnostics=json` emits JSON Lines. |
| `tessrc build <file>` | Compile to a native executable via MIR and the self-hosted x86-64 backend; supports `--emit-mir`, `--emit-mb`, `--emit-asm`, `--emit-obj`, `--debug`, and `--json-errors`. |
| `tessrc run <file> [-- args...]` | Build and run, forwarding arguments and the program exit code. |
| `tessrc test <file\|dir>` | Run `test` blocks in isolated subprocesses (TAP or `--format=json`). |
| `tessrc fmt <file\|dir>` | Token-level canonical formatting; `--check` reports files that would change. |
| `tessrc doc <file\|dir>` | Generate Markdown or HTML API docs from `///` comments. |
| `tessrc dap <file> [-- args...]` | Build with debug information and proxy `lldb-dap`. |

### Quick Start

```bash
git clone https://github.com/tess-ai-lang/compiler.git
cd compiler

cargo build
cargo test

# Run a ready-to-build sample
cd tessrc
cargo run -- run ../demo/hello/hello.tess
```

For the full language specification, CLI reference, milestones, and known limitations, see the [`compiler` README](https://github.com/tess-ai-lang/compiler/blob/main/README.md).

---

## 简体中文

`tess-ai-lang` 组织开发 **Tess** —— 一门面向 AI 编写的静态类型、提前编译（AOT）编程语言，让 AI 编写、阅读与修复代码的可靠性达到人类工程师的水平 —— 以及它的编译器、工具链、包仓库与标准网络库。

Tess 的语法刻意保持显式且可局部判定：用花括号而非缩进语义、强制分号、条件必须加括号；没有宏、没有重载、没有隐式转换、没有继承、没有 truthiness、没有 `null`、没有异常、没有隐式返回。所有表达式在编译期完成全量类型推导；无法判定的表达式一律报编译错误，绝不静默退化为动态类型。

### 仓库一览

| 仓库 | 说明 |
| --- | --- |
| [`compiler`](https://github.com/tess-ai-lang/compiler) | 核心仓库：Tess 语言、Rust 参考编译器（`tessrc`）、用 Tess 编写的自举编译器（`tessc`）、语言规范、示例程序与部署资源。 |
| [`tailor`](https://github.com/tess-ai-lang/tailor) | `tailor` 命令行工具：`.tlb`（Tess Library）包的搜索、安装、发布与构建驱动。 |
| [`tailor-server`](https://github.com/tess-ai-lang/tailor-server) | `.tlb` 包集中管理服务端：提供上传、查询、下载与删除 API，写操作支持可选的 Bearer Token 鉴权。 |
| [`net`](https://github.com/tess-ai-lang/net) | `tess.net`：以含源码的 L2 插件包形式发布的标准 Socket 网络库，覆盖 TCP/UDP、域名解析与 Socket 选项。 |
| [`http`](https://github.com/tess-ai-lang/http) | `tess.http`：基于 `tess.net` 的 HTTP/1.1 与 HTTPS/TLS 客户端、服务端辅助与协议编解码。 |
| [`home`](https://github.com/tess-ai-lang/home) | [tessc.org](https://tessc.org) 官方网站源码，基于 Vue 3、Vite 与 Markdown 内容。 |
| [`.github`](https://github.com/tess-ai-lang/.github) | 组织主页与社区配置。 |

---

## 语言特性

- **零歧义、AI 优先的语法。** 每条规则都是局部的、可机械判定的：显式 `{}` 块、`;` 语句终止、条件必须加括号，且不引入自动分号插入。同一段 token 序列只有一种合法解析。
- **全量静态类型系统。** 函数体类型全量推导，签名与字段显式声明，泛型单态化，`Option`/`Result` 配合 `?` 让每条失败路径都显式可见；不存在动态逃逸口。
- **AOT 原生代码生成。** 编译器经目标无关 MIR 生成自研 x86-64 汇编，由自研汇编器编码为目标文件，再用自研 `tessrc-link` 链接 Tess runtime 归档为原生可执行文件；不依赖 LLVM、`clang`、`as`、`cc`，没有解释器，也没有运行期 JIT。
- **自举能力。** `tessc/` 用 Tess 重写编译器，能够独立生成原生可执行文件，并以完整管线检查自身源码零诊断；在错误码 + 行列区间上须与参考实现保持一致。
- **结构化诊断。** 稳定的分段错误码（`E1xxx`–`E9xxx`、`R1xxx`、`R11xx`）、1-based 行列区间、确定性排序，并同时提供人类可读与 JSON Lines（含 `code`、`severity`、`message`、`span`、`notes`、`fixes`）两种输出。
- **完整的 CLI 工具链。** 单个二进制即提供 `check`、`build`、`run`、`test`、`fmt`、`doc`、`dap`。
- **C ABI 与插件。** 稳定的 C ABI 共享库（`.dll`/`.so`/`.dylib`），配套生成的头文件与 `.tessabi.json` 契约，以及打包为 `.tlb` Tess Library 归档的类型安全动态/静态源码插件。

### 语言速览

```tess
struct P {
    pub var x: Int,
}

impl P {
    fn bump(self: &var Self) -> Unit {
        self.x += 1;
        return;
    }
}

fn main() -> Unit {
    var p = P { x: 1 };
    p.bump();
    print(format("{}", p.x));
    return;
}
```

显式 `return;`、强制分号、显式参数类型、`&var Self` 表示原地可变借用，没有隐藏控制流，也没有隐式转换。

### CLI 速览

| 命令 | 说明 |
| --- | --- |
| `tessrc check <file\|dir>` | 词法、语法与语义检查；`--diagnostics=json` 输出 JSON Lines。 |
| `tessrc build <file>` | 经 MIR 与自研 x86-64 后端编译为原生可执行文件；支持 `--emit-mir`、`--emit-mb`、`--emit-asm`、`--emit-obj`、`--debug`、`--json-errors`。 |
| `tessrc run <file> [-- args...]` | 构建并运行，透传参数与程序退出码。 |
| `tessrc test <file\|dir>` | 在独立子进程中运行 `test` 块（默认 TAP，`--format=json` 输出 JSON Lines）。 |
| `tessrc fmt <file\|dir>` | token 级规范格式化；`--check` 仅报告将被修改的文件。 |
| `tessrc doc <file\|dir>` | 从 `///` 注释生成 Markdown 或 HTML API 文档。 |
| `tessrc dap <file> [-- args...]` | 构建带调试信息的产物，代理 `lldb-dap`。 |

### 快速开始

```bash
git clone https://github.com/tess-ai-lang/compiler.git
cd compiler

cargo build
cargo test

# 运行自带示例
cd tessrc
cargo run -- run ../demo/hello/hello.tess
```

完整语言规范、CLI 参考、里程碑与已知限制见 [`compiler` 仓库 README](https://github.com/tess-ai-lang/compiler/blob/main/README.zh-CN.md)。

---

<div align="center">

MIT License · Copyright © 2026 delly.net

</div>
