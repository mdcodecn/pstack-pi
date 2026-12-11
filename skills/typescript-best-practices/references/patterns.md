# TypeScript 模式库

`SKILL.md` 里每条规则的代码示例。背后的原则与语言无关，见 **type-system-discipline** 和 **boundary-discipline** 两个原则叶子。

## 品牌类型

给原始值加品牌，让它们无法混用。在边界处校验一次，下游代码就信任这个类型。

```ts
type AgentId = string & { readonly __brand: "AgentId" };

function isAgentId(input: string): input is AgentId {
  return isUUID(input);
}

function parseAgentId(input: string): AgentId {
  if (!isAgentId(input)) throw new Error(`Invalid agent id: ${input}`);
  return input;
}

function focusAgent(id: AgentId): void {
  /* input is trusted */
}
```

统一用 `readonly __brand: 'X'` 这个形状，不要另造一套约定。

## 可辨识联合

用字面量判别式建模各个变体。所有变体共用同一个字段名、每个变体的取值唯一，于是不可能的组合根本无法表达。

```ts
// Don't. Boolean + optionals lets contradictory states exist.
type DiffState = { loading: boolean; diff?: GitDiff; error?: string };

// Do. Only valid states exist.
type DiffState =
  | { kind: "loading" }
  | { kind: "ready"; diff: GitDiff }
  | { kind: "error"; error: string };
```

判别式字段名只选一个（`kind`、`type` 或 `tag`），并守住它。

## 构造式建模

用全部合法的部分拼出类型，而不是拿宽松类型配运行时检查去限制它。

非空，用变长元组：

```ts
type NonEmpty<T> = [T, ...T[]];

// Don't: T[] plus a length check every caller must repeat
function pickWinner(entries: string[]): string {
  if (entries.length === 0) throw new Error("no entries");
  return entries[Math.floor(Math.random() * entries.length)];
}

// Do: an empty value of the type can't exist
function pickWinner(entries: NonEmpty<string>): string {
  return entries[Math.floor(Math.random() * entries.length)];
}
```

拿到的是普通 `T[]` 时，用守卫收窄一次，这个事实就随类型传播下去：

```ts
const isNonEmpty = <T>(arr: T[]): arr is NonEmpty<T> => arr.length > 0;
```

偶数长度，用成对：

```ts
type Pairs<T> = [T, T][];
```

时间区间，用起点加时长：

```ts
// Don't: a comment holds the invariant
type TimeRange = { start: Date; end: Date }; // start <= end

// Do: a negative range can't be written; derive end when needed
type TimeRange = { start: Date; durationMs: number };
```

`durationMs` 保持普通 `number`。只有当真可能把裸数字传到期望时长的位置时，才按品牌类型那节给它加品牌，不要习惯性加。选那个让坏状态无法构造的表示，然后在上面暴露你需要的读法（`pairs.flat()`、一个 `rangeEnd()` helper）。

## 最简单的全函数类型

不要把所有东西都加强。它对每个操作都是全函数时就保持 `T[]`：

```ts
const sum = (xs: number[]) => xs.reduce((a, b) => a + b, 0); // [] is 0, fine
```

松类型在使用处逼你说谎时才加强。迹象是 `!`、`arr[0] as T`，和一句「绝不该发生」的抛错：

```ts
// Don't: partiality smuggled past the compiler
function newestSession(sessions: Session[]): Session {
  return sessions.at(0)!;
}

// Do: strengthen the input; the assertion disappears
function newestSession(sessions: NonEmpty<Session>): Session {
  return sessions[0];
}
```

把返回类型放宽成 `Session | undefined` 是另一种全函数签名。

## `unknown` 优于 `any`

外部数据永远是 `unknown`，使用前先收窄。

```ts
// Don't
function handle(input: any) {
  return input.foo.bar;
}

// Do
function handle(input: unknown) {
  if (typeof input === "object" && input !== null && "foo" in input) {
    // narrowed; compiler verifies access
  }
}
```

外部来源包括 RPC 载荷、`JSON.parse`、`postMessage`、IPC、文件内容、环境变量、数据库结果。

## 先 schema，再手写守卫

给外部数据写逐属性类型守卫之前，先找仓库里的运行时 schema 库和已有 schema。让一份 schema 独占校验，TypeScript 类型从它推导。不要同时养一份 schema、一份重复的 interface 和一个守卫，它们会长歪。

```ts
import { z } from "zod";

const UserSchema = z.object({
  id: z.string().uuid(),
  role: z.enum(["admin", "member"]),
});

type User = z.infer<typeof UserSchema>;

function parseUser(input: unknown): User {
  return UserSchema.parse(input);
}
```

失败是预期分支时用 `safeParse`。仓库用的是别的 schema 库就用它的等价推导助手。不要为了一个守卫新增 schema 依赖。这条规则优先用代码库已经信任的那套 schema 体系。

## 不用 `as` 断言

每个 `as` 都是一次潜在的运行时崩溃。只在类型系统已经核实过这个声称之后才断言。

```ts
import { z } from "zod";

// Don't
const user = data as User;

// Don't
function isUser(data: unknown): data is User {
  return typeof data === "object" && data !== null && "id" in data;
}

// Do
const userSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof userSchema>;

function parseUser(data: unknown): User {
  return userSchema.parse(data);
}
```

类型先行时，给校验器标注它证明的那个类型。这样编译器会拒绝一个证明得比该类型少的校验器：把下面这个对象的 `name` 去掉，赋值就编译不过。

```ts
type User = { id: string; name: string };

const userSchema: z.ZodType<User> = z.object({ id: z.string(), name: z.string() });
```

把已有代码里的 `as` 重构掉时，先弄清 TypeScript 为什么推导不出来：

- 缺判别式：加一个，改成可辨识联合。
- 来源类型过宽（例如 `Record<string, unknown>`）：收窄它。
- 未经类型的边界：用拥有这个形状的 schema 解析。确实没有 schema 才加一个。
- 真的无法表达：用品牌类型或 `satisfies`。

## 收窄的顺序

从最好到万不得已：

1. **可辨识联合的 switch / if。** 编译器自动收窄。
2. **`in` 运算符。** `"key" in obj` 收窄到含该键的变体。
3. **`typeof` / `instanceof`。** 用于原始值和类实例。
4. **自定义类型守卫。** 上面都不够时。
5. **`as` 断言。** 只在校验之后。

```ts
function area(s: Shape): number {
  if ("radius" in s) return Math.PI * s.radius ** 2; // narrowed to circle
  return s.width * s.height; // narrowed to rect
}
```

## 类型守卫

守卫必须真的核实它声称的东西。说谎的守卫比 `as` 更糟。

```ts
function isCircle(s: Shape): s is Shape & { kind: "circle" } {
  return s.kind === "circle";
}
```

能靠判别式收窄就优先用它。

## 穷尽性

在 default 分支里把判别式赋给一个 `never` 类型的局部变量。

```ts
// Value-returning switch
function area(s: Shape): number {
  switch (s.kind) {
    case "circle":
      return Math.PI * s.radius ** 2;
    case "rect":
      return s.width * s.height;
    default: {
      const _exhaustive: never = s;
      return _exhaustive;
    }
  }
}

// Void switch
function handle(s: Shape): void {
  switch (s.kind) {
    case "circle":
      drawCircle(s);
      break;
    case "rect":
      drawRect(s);
      break;
    default: {
      const _exhaustive: never = s;
      void _exhaustive;
    }
  }
}
```

有返回值的 switch 用 return 式，语句式 switch 用 void 式。

## `satisfies` 优于 `as`

`satisfies` 校验值但不把字面量类型放宽。

```ts
// Don't. Widens, loses literal types.
const config = { theme: "dark", cols: 3 } as Config;

// Do. Validates AND preserves literal types.
const config = { theme: "dark", cols: 3 } satisfies Config;
// config.theme is "dark" (literal), not string
```

## 边界校验

数据流入处校验一次，边界之内信任类型。见 **boundary-discipline** 原则叶子。

- **线格式**（proto、JSON-RPC）：解析时开 `ignoreUnknownFields`，好让向前兼容的改动不会打断旧客户端。
- **持久化的 JSON：** 带版本的 blob，解析包一层 try/catch。
- **不要重复校验**，不要在调用链深处再验一遍。

## 从 schema 派生类型

某个 `.proto`、OpenAPI 规格、GraphQL schema 或数据库迁移已经定义了形状时，从生成的类型派生，不要手抄一份。

```ts
// Don't. Duplicate shape, drifts when the schema changes.
type CheckSummary = {
  totalCount: number;
  checks: { name: string; status: string }[];
};
function renderChecks(s: CheckSummary) {
  /* ... */
}

// Do. Derive from the generated schema type.
import type { ChecksMessage } from "<generated module>";
function renderChecks(s: Pick<ChecksMessage, "totalCount" | "checks">) {
  /* ... */
}
```

在写新 interface 之前，先想 `Pick`、`Omit`、`Parameters`、`ReturnType`、`Awaited`、`typeof`。

## 对象参数

```ts
// Don't. Swap two args, still compiles.
openFile(uri, {
  startLineNumber: 10,
  startColumn: 1,
  endLineNumber: 10,
  endColumn: 1,
});

// Do. Order-independent, self-documenting.
openFile({
  uri,
  selection: {
    startLineNumber: 10,
    startColumn: 1,
    endLineNumber: 10,
    endColumn: 1,
  },
});
```

热路径上不用：逐帧渲染、分词器、解析器，以及任何分配开销要紧的紧循环。
