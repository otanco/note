# 01. TypeScriptの最低限（C言語経験者向け）

この章は **TypeScriptだけ**に絞ります。JavaScriptの基礎は扱いません。

## 1. TypeScriptとは

TypeScriptは、コードに**型**を書ける言語です。

```ts
const age: number = 20;
const name: string = "Alex";
```

C言語に近い感覚で読むと、次のようになります。

| C言語 | TypeScript |
|---|---|
| `int age = 20;` | `const age: number = 20;` |
| `char *name` | `const name: string = "Alex";` |
| `int add(int a, int b)` | `function add(a: number, b: number): number` |

型は「この値はどの種類か」をコンパイル時に検査するためのものです。実行時に型検査が行われるわけではありません。

## 2. 変数: `const` と `let`

```ts
const count: number = 1;
let message: string = "hello";

message = "hello world"; // OK
// count = 2;            // constなので再代入できない
```

原則として `const` を先に考え、再代入が必要な場合だけ `let` を使います。

## 3. 関数

```ts
function add(a: number, b: number): number {
  return a + b;
}
```

- `a: number`, `b: number`: 引数の型
- `: number`: 戻り値の型
- `return`: 値を返す

短い関数はアロー関数でも書けます。

```ts
const add = (a: number, b: number): number => a + b;
```

## 4. オブジェクトと配列

C言語の構造体に近いのがオブジェクトです。

```ts
type User = {
  name: string;
  age: number;
};

const user: User = { name: "Alex", age: 20 };
console.log(user.name);
```

配列は次のように書きます。

```ts
const numbers: number[] = [1, 2, 3];

for (const number of numbers) {
  console.log(number);
}
```

## 5. モジュール: `import` と `export`

コードをファイルに分ける仕組みです。

```ts
import { getLlama } from "node-llama-cpp";
import path from "path";
import type { Plan } from "../../helper/json-parser.ts";
```

- `import { ... }`: 名前付きのエクスポートを取り込む
- `import path from ...`: デフォルトのエクスポートを取り込む
- `import type`: 型だけを取り込み、実行コードには残さない

このプロジェクトではローカルファイルの import に `.ts` を付ける場合があります。

## 6. 非同期処理: `async` / `await`

AIモデルの読み込みやAPI通信は時間がかかります。そこで非同期処理を使います。

```ts
async function loadModel(): Promise<string> {
  const result: string = await readModel();
  return result;
}
```

- `async`: 非同期関数であることを示す
- `Promise<string>`: 将来 `string` が得られることを示す型
- `await`: 結果が返るまで待つ

C言語の同期関数と比べると、「完了を待つ場所」を `await` で明示する、という感覚です。

このプロジェクトの例では、ファイルの先頭で `await` を使う **トップレベル await** もあります。

## 7. エラー処理

```ts
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof Error) {
    console.error(error.message);
  }
}
```

C言語のエラーコード返却に近い考え方で、失敗を `try` / `catch` でまとめて扱います。

## まず覚える5つ

1. `: number`、`: string` などの型
2. `const` と `let`
3. オブジェクトと配列
4. `import` / `export`
5. `async` / `await` / `Promise`

この5つが読めれば、まずはプロジェクトのコードを追えます。
