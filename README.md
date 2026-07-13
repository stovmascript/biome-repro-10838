# Reproduction: `useSortedAttributes` duplicates a JSX attribute and deletes another

Reproduction for [biomejs/biome#10838](https://github.com/biomejs/biome/issues/10838), which has the analysis: trigger conditions, version matrix, and why the playground can't show this.

## Steps

```bash
pnpm install
pnpm repro       # biome check --write --only=assist/source/useSortedAttributes repro.tsx
git diff repro.tsx
```

Input (`repro.tsx`):

```tsx
export const A = <Outer z="x" a={<Inner z={1} a={2} />} />
```

**Expected** — attributes sorted on both elements, nothing lost:

```tsx
export const A = <Outer a={<Inner a={2} z={1} />} z="x" />;
```

**Actual** — `a={…}` is duplicated and `z="x"` is silently deleted, with exit code 0 and nothing reported:

```tsx
export const A = <Outer a={<Inner a={2} z={1} />} a={<Inner a={2} z={1} />} />;
```

## Other scripts

- `pnpm repro:config` — same corruption via plain `biome check --write` with the assist enabled in `biome.json`; the follow-up `lint/suspicious/noDuplicateJsxProps` diagnostic fires on the already-corrupted output.
- `pnpm repro:variants` — runs the trigger-condition matrix in `variants/`: `a-both-unsorted.tsx` and `d-nested-in-arrow-function.tsx` corrupt, the other three sort correctly.
