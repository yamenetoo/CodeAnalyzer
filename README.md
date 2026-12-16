# CodeAnalyzer — C++ source scanning and timing experiments

Python research utilities for inspecting C++ class definitions and experimenting with execution-time measurement.

## Source files

| File | Purpose |
|---|---|
| [scanner.py](scanner.py) | Parallel scan of C++ class and struct definitions; prioritizes headers and skips forward declarations |
| [WCET Measurement.py](WCET%20Measurement.py) | Experimental timing harness containing an embedded C++ benchmark |

## Try the scanner

Clone the repository, open a Python session from its root and supply a local C++ source directory:

```python
from scanner import scan_class_locations_parallel

locations = scan_class_locations_parallel("./your-cpp-source", output_json="classes.json")
print(locations)
```

The scanner uses Python's standard library, with optional tqdm for progress display. The timing harness uses subprocesses and embedded C++ source; inspect its compiler and environment requirements before running.

## Limitations

The scanner is heuristic, not a full C++ parser. Simple class names can collide across namespaces. Observed benchmark timings are not certified worst-case execution-time bounds. No automated test suite is included in this checkout.

See [LICENSE](LICENSE) for reuse terms. Report issues with a minimal example and environment details.

## Related C++ analysis tools

- [cppdep](https://github.com/yamenetoo/cppdep) — Dependency graphs and runtime modeling.
- [sbmmod](https://github.com/yamenetoo/sbmmod) — Statistical module discovery.

If this research is useful to you, consider starring the repository to bookmark it. Feedback and reproducible issue reports are welcome.
