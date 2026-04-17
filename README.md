# micro-swe

Lightweight software engineering agent optimized for line-level diff matching.
Targets Bittensor subnet 66 scoring harness with locality-aware file ordering.

## Getting started

```bash
cd agent
npm ci
npm run build
```

## Approach

Dual-mode task classification (small vs multi-file) with adaptive discovery
cutoffs. Prioritizes editing near existing logic over strict alphabetical
ordering. Uses pi-mono TypeScript framework with flash model backend.
