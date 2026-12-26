# AGENTS.md — Maintenance & PR Rules (`plot.sdr`)

Zero-dependency Grammar of Graphics (`ggplot2` + `patchwork`) visualization library for Sidra (`native`, `wasm32`, `ios`).

## Branch, Worktree & Pull Request Workflow (No Direct Push to `main`)

`main` is protected on GitHub and gated by `Test (linux-x86_64)`. `Test (darwin-arm64)` runs automatically on `push` to `main`, `workflow_dispatch`, PRs touching `native/*.m` or `sidra.toml`, or PRs labeled `run-macos`.

1. **Never edit or commit directly on `main` in `~/code/plot.sdr`**:
   - Keep `~/code/plot.sdr` strictly on clean `main` (`git pull --ff-only`).
   - Always open an isolated `git worktree` on a feature/fix branch (`git -C ~/code/plot.sdr worktree add -b <type>/<topic> <workspace>/plot-wt origin/main`).
2. **Open a Pull Request & wait for CI before merging**:
   - Push your branch (`git push -u origin <branch>`), open a PR via `gh pr create`, and merge only after `Test (linux-x86_64)` (and `Test (darwin-arm64)` when triggered) passes.
   - Do not self-merge breaking public API changes without user review.

## Architecture & Invariants

1. **Zero external package dependencies**:
   - Keep `sidra.toml` free of `[deps]` so `plot.sdr` core (`plot.table`, `plot.color`, `plot.scene`, `plot.scale`, `plot.stat`, `plot.theme`, `plot.ast`, `plot.render*`, `plot.svg`) stays 100% pure Sidra and builds cleanly for `wasm32`, `ios`, `macos`, and `linux`.
2. **Backend parity over `PlotScene` IR**:
   - Every visual primitive in `src/scene.sdr` (`DrawCmd`) must render consistently across:
     - `src/svg.sdr` (pure Sidra SVG)
     - `native/plot_png_macos.m` (CoreGraphics + CoreText + ImageIO)
     - `native/plot_png_software.c` (zero-dependency pure-C99 AA rasterizer + PNG writer for Linux)
3. **Pure data AST (no closures inside `Plot` / `PlotSpec` / `PlotPart`)**:
   - Keep `Plot`, `PlotSpec`, and `PlotPart` monomorphic without closure fields so `+` (`Add Plot PlotPart Plot`), `|`, and `/` always resolve unambiguously.
4. **Iterative traversal & finiteness safety**:
   - Always use `isFinite` (not just `!isNan`) when scanning domains, ticks, and stats.
   - Store polylines/polygons in `Vec Point2` and iterate with `while` loops (never recursive `List` traversal) to prevent stack overflow on large datasets.

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
clang -std=c99 -O2 -Wall -Wextra -Werror -c native/plot_png_software.c -o /dev/null
```

## 纯 Sidra 工程铁律

- **纯 Sidra 铁律**：本仓库业务逻辑一律用纯 Sidra（`.sdr`）编写，只允许最小平台宿主胶水（如系统/Web/Metal/Audio API 桥接）；严禁绕道用 TS/JS/Swift/Python 等写业务逻辑。若 Sidra 语言或标准库对目标平台支持不足，优先补齐 Sidra 自身能力而非在下游绕道。
- **Verify 规范**：可判定不变量优先用 `sidra verify`（`verified def`）覆盖并接入热路径单一事实来源；严禁手写脱离生产迁移函数的独立纸面 `*_protocol.sdr` 模型。
