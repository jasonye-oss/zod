<p align="center">
  <img src="logo.svg" width="200px" align="center" alt="Zod logo" />
  <h1 align="center">Zod</h1>
  <p align="center">
    TypeScript 优先的静态类型推断 Schema 校验库
    <br/>
    作者：<a href="https://x.com/colinhacks">@colinhacks</a>
  </p>
</p>
<br/>

<p align="center">
<a href="https://github.com/colinhacks/zod/actions?query=branch%3Amain"><img src="https://github.com/colinhacks/zod/actions/workflows/test.yml/badge.svg?event=push&branch=main" alt="Zod CI status" /></a>
<a href="https://opensource.org/licenses/MIT" rel="nofollow"><img src="https://img.shields.io/github/license/colinhacks/zod" alt="License"></a>
<a href="https://www.npmjs.com/package/zod" rel="nofollow"><img src="https://img.shields.io/npm/dw/zod.svg" alt="npm"></a>
<a href="https://discord.gg/KaSRdyX2vc" rel="nofollow"><img src="https://img.shields.io/discord/893487829802418277?label=Discord&logo=discord&logoColor=white" alt="discord server"></a>
<a href="https://github.com/colinhacks/zod" rel="nofollow"><img src="https://img.shields.io/github/stars/colinhacks/zod" alt="stars"></a>
</p>

<div align="center">
  <a href="https://zod.dev/api">官方文档</a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://discord.gg/RcG33DQJdf">Discord</a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://twitter.com/colinhacks">𝕏</a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <a href="https://bsky.app/profile/zod.dev">Bluesky</a>
  <br />
  <br />
  <a href="README.md">English</a>
  <span>&nbsp;&nbsp;•&nbsp;&nbsp;</span>
  <b>简体中文</b>
</div>

<br/>
<br/>

### [阅读完整文档 →](https://zod.dev/api)

<br/>
<br/>

## 什么是 Zod？

Zod 是一个 TypeScript 优先的数据校验库。只需定义一个 Schema 并用它来解析数据，即可获得经过严格校验的强类型结果。

```ts
import * as z from "zod";

const User = z.object({
  name: z.string(),
});

// 一些未受信任的数据...
const input = {
  /* stuff */
};

// 解析后的结果已完成校验且具备类型安全！
const data = User.parse(input);

// 可以放心使用解析后的数据 :)
console.log(data.name);
```

<br/>

## 核心特性

- 零外部依赖
- 同时兼容 Node.js 与所有现代浏览器
- 体积小巧：核心产物仅 `2kb`（gzip 压缩后）
- 不可变 API：每个方法均返回新实例
- 接口简洁直观
- 同时支持 TypeScript 与纯 JavaScript
- 内置 JSON Schema 转换支持
- 拥有庞大的开源生态系统

<br/>

## 安装

```sh
npm install zod
```

<br/>

## 基础用法

在执行任何其他操作之前，需要先定义一个 Schema。下面以一个简单的对象 Schema 为例进行演示。

```ts
import * as z from "zod";

const Player = z.object({
  username: z.string(),
  xp: z.number(),
});
```

### 解析数据

对于任意 Zod Schema，均可通过 `.parse` 校验输入数据。校验通过后，Zod 会返回一个强类型的输入数据*深拷贝（deep clone）*。

```ts
Player.parse({ username: "billie", xp: 100 });
// => 返回 { username: "billie", xp: 100 }
```

**注意** — 如果 Schema 中使用了异步 API，例如异步 [refinements（细化校验）](https://zod.dev/api#refinements) 或 [transforms（数据转换）](https://zod.dev/api#transforms)，则需改用 `.parseAsync()` 方法。

```ts
const schema = z.string().refine(async (val) => val.length <= 8);

await schema.parseAsync("hello");
// => "hello"
```

### AOT 预先编译（AOT compilation）

对于高频校验热路径，`z.compile(schema)` 会返回一个带有预先编译（AOT）快速路径的 Schema 副本。合法输入会走编译后的快速路径；非法输入则会回退到常规解析器，从而保持完全一致的错误报告机制。

在涵盖 55 个 Schema 的基准测试中，中位加速比为 **2.4x**，且随单次解析的工作量线性扩展：大型对象数组约为 ~9x，20 个键的对象约为 ~9x，嵌套对象约为 ~4.5x；而孤立的 `z.string()` 则无明显加速——编译优化消除了按节点分发与对象分配开销，但单次 `typeof` 检查本身不存在这类开销。

```ts
const CompiledPlayer = z.compile(Player);

CompiledPlayer.parse({ username: "billie", xp: 100 });
```

如需为导入后构造的全部 Schema 全局启用编译：

```ts
import "zod/compile"; // 请放置在定义 Schema 的模块之前
```

注意事项：

- 编译依赖 `new Function`。当设置了 `z.config({ jitless: true })`（例如 CSP 环境）时，全局模式会自动禁用；而显式调用 `z.compile()` 属于手动开启。
- 包含异步 refinement 或 transform 的 Schema 以及少数其他结构无法被编译。这不会报错：`z.compile()` 会原样返回该 Schema 并继续使用常规解析器，与全局模式的行为完全一致。若需报错提示，可传入 `{ strict: true }` 以改为抛出 `ZodCompileAsyncError` / `ZodCompileUnsupportedError`。
- 当输入无效时，refinement 与 transform 可能会执行两次（先走快速路径，失败后再回退执行常规路径）。
- 从已编译 Schema 衍生出的新 Schema（如调用 `.refine()`、`.extend()` 等）为未编译状态——请对最终 Schema 执行编译。

详情请参阅 [`compile` 文档](https://zod.dev/compile)。

### 错误处理

当校验失败时，`.parse()` 方法会抛出一个 `ZodError` 实例，其中包含关于校验问题的细粒度诊断信息。

```ts
try {
  Player.parse({ username: 42, xp: "100" });
} catch (err) {
  if (err instanceof z.ZodError) {
    err.issues;
    /* [
      {
        expected: 'string',
        code: 'invalid_type',
        path: [ 'username' ],
        message: 'Invalid input: expected string, received number'
      },
      {
        expected: 'number',
        code: 'invalid_type',
        path: [ 'xp' ],
        message: 'Invalid input: expected number, received string'
      }
    ] */
  }
}
```

为避免编写 `try/catch` 代码块，可使用 `.safeParse()` 方法直接获取一个普通结果对象，其中包含成功解析后的数据或 `ZodError` 实例。其返回类型为[可辨识联合类型（discriminated union）](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)，便于同时处理成功与失败两种分支。

```ts
const result = Player.safeParse({ username: 42, xp: "100" });
if (!result.success) {
  result.error; // ZodError 实例
} else {
  result.data; // { username: string; xp: number }
}
```

**注意** — 如果 Schema 中使用了异步 API，例如异步 [refinements](https://zod.dev/api#refinements) 或 [transforms](https://zod.dev/api#transforms)，则需改用 `.safeParseAsync()` 方法。

```ts
const schema = z.string().refine(async (val) => val.length <= 8);

await schema.safeParseAsync("hello");
// => { success: true; data: "hello" }
```

### 类型推断

Zod 能够根据 Schema 定义自动推断出静态类型，可通过 `z.infer<>` 工具类型提取并用于业务代码中。

```ts
const Player = z.object({
  username: z.string(),
  xp: z.number(),
});

// 提取推断出的类型
type Player = z.infer<typeof Player>;

// 在代码中使用该类型
const player: Player = { username: "billie", xp: 100 };
```

在某些情况下，Schema 的输入类型与输出类型可能不同。例如 `.transform()` API 可将输入从一种类型转换为另一种类型。此时可以分别提取输入类型与输出类型：

```ts
const mySchema = z.string().transform((val) => val.length);

type MySchemaIn = z.input<typeof mySchema>;
// => string

type MySchemaOut = z.output<typeof mySchema>; // 等价于 z.infer<typeof mySchema>
// number
```

---

> **翻译说明（Translation Disclaimer）**
> 本文档由社区志愿者（[@JasonYeYuhe](https://github.com/JasonYeYuhe)）人工翻译并维护，旨在降低中文开发者的阅读门槛。最后同步日期：2026年12月17日。若译文与英文原版存在任何出入或滞后，请以 [英文原版 (README.md)](README.md) 为准。欢迎通过 PR 协助改进译文！
