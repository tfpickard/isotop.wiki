# isotop

A process visualizer for the terminal on Linux and macOS, written in Rust. It samples the operating system, builds a 3D scene, rasterizes it on the GPU (wgpu) or the CPU, and shows the frames through the Kitty graphics protocol. Ghostty is the primary terminal; Kitty also works.

The repository is the source of truth for documentation. These pages are a map, not a copy, so they cannot drift out of date.

| Where | What |
|---|---|
| [README](https://github.com/tfpickard/isotop#readme) | Usage, keys, views |
| [AGENTS.md](https://github.com/tfpickard/isotop/blob/main/AGENTS.md) | Pipeline, file table, invariants, gates, code conventions |
| [docs/VIEW_CONVENTIONS.md](https://github.com/tfpickard/isotop/blob/main/docs/VIEW_CONVENTIONS.md) | Rules every new view and building block follows |
| [docs/ROADMAP.md](https://github.com/tfpickard/isotop/blob/main/docs/ROADMAP.md) | Planned views, prerequisites and building blocks |
| [docs/METRICS.md](https://github.com/tfpickard/isotop/blob/main/docs/METRICS.md) | Generated code metrics |

See [[Roadmap and Project]] for planned work and [[Contributing]] for how to take an item.
