Install:

```
bun install
```

OK - No optimized:

```
bunx hono request -XPOST -d '{"foo":"bar"}' src/index.ts
```

NG - Optimized:

```
bunx hono optimize -o dist/optimized.js src/index.ts
bunx hono request -XPOST -d '{"foo":"bar"}' dist/optimized.js
```

OK - Optimized with `--no-request-body-api-removal`

```
bunx hono optimize -o dist/optimized.js --no-request-body-api-removal src/index.ts
bunx hono request -XPOST -d '{"foo":"bar"}' dist/optimized.js
```
