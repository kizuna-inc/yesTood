# yes-tood
### No `useState` only `ｙｅｓＴｏｏｄ`
A small TypeScript package that exports React's `useState` hook as `yesTood`.

## Requirements

- Node.js with support for ES modules
- pnpm `12.31.0`

## Install

```sh
pnpm install
```

## Build

Compile the TypeScript source from `bin/` into `dist/`:

```sh
pnpm run build
```

## Usage

Import `yesTood` from the compiled package and call it inside a React component or custom hook, following the normal [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks):

```ts
import { yesTood } from "yes-tood";

function Counter() {
  const [count, setCount] = yesTood(0);

  return <button onClick={() => setCount((value) => value + 1)}>{count}</button>;
}
```

`yesTood` is an alias for React's `useState`; it has the same arguments, return value, and usage constraints.

## License

MIT
