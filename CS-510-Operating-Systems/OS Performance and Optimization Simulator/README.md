# OS Performance and Optimization Simulator

A Python diagnostic exercise that reports host resource statistics and demonstrates basic concurrent execution. It is intended for learning system behavior, not for production monitoring or benchmarking.

## Implementation

- Reports file metadata and disk capacity using `os` and `psutil`.
- Reports virtual memory, swap, CPU utilization and process information.
- Starts and joins two threads to demonstrate execution and identification.
- Demonstrates handling a division-by-zero exception.

[Source code](main.py)

## Running locally

Use Python 3.11 or newer (`datetime.UTC` is used). Install psutil in an isolated environment and run the script from its directory. The repository includes a local `psutil` directory; if it is incompatible with your platform, copy `main.py` to a clean working directory before installing the dependency.

```sh
python -m pip install psutil
python main.py
```

## Validation and limitations

Output depends on the host and permissions. No benchmark or test pass is asserted. A future improvement would separate resource collection from display and add mocked tests for resource metrics.
