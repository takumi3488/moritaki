# もりた記

ブックレビューサイトです。

[https://moritaki.takumi3488.com/](https://moritaki.takumi3488.com/)

## 使用技術

- TypeScript
- Python
- Gatsby(React)
- Github Actions
- Github Pages
- Bun(パッケージ管理・型チェック・整形・lint)

## 開発

[Bun](https://bun.com/) 1.5 を使います。Gatsby 自体は Node.js で動きます。

```bash
bun install
bun run dev         # 開発サーバー(src/gatsby-types.d.ts もここで生成)
bun run typecheck   # 型チェック(src/gatsby-types.d.ts が必要)
bun run lint
bun run fmt --check
bun run build
```

`devDependencies` の `ajv` は、`ajv-keywords` 5 と組になる ajv 8 を `node_modules` 直下に置くためのものです。外すと `gatsby build` が `ajv/dist/compile/codegen` を見つけられずに失敗します。
