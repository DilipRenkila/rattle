# Three small programs

Built on x86-64 Linux with the bootstrapped compiler at commit 3237c149.

| Program | Command | Result |
|---|---|---|
| `sum` | `bazel run //tests/mine/sum` | proved safe with no proofs written, prints `4 items, total 480` |
| `good_index` | `bazel build //tests/mine/good_index` | `v[2]` of a 3-element array, proved in bounds automatically |
| `bad_index` | `bazel build //tests/mine/bad_index` | refused: `goal in_bounds-v, line 3 : 3 < 3` |

`bad_index` is the point. Rust compiles it and panics at run time. Rattle has no run-time bounds check, so it rejects the program at compile time.
