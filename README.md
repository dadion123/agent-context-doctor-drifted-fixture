# Agent Context Doctor Drifted Fixture

This repository is intentionally misconfigured.

It exists as public evidence for Agent Context Doctor GitHub annotations and SARIF output. A failing workflow is expected.

## Setup

```bash
pnpm install
pnpm test
pnpm run build
pnpm run lint
```

## 日本語のメモ

この fixture は、日本語を含む repository で AI エージェント向け文脈の言語指示が欠けている状態も検出するためのものです。実運用の手本ではありません。CI が赤くなることが期待されます。
