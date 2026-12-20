# Raja Babu

I build Python services for clinical data integration at Qure.ai. I previously worked on gift card payments as an SDE intern at Amazon India.

My open-source work focuses on what happens when a write, a request or a worker fails.

## Linux I/O and storage

- [Delta Lake in Rust · merged #5153](https://github.com/delta-io/delta-rs/pull/5153) — I reproduced lost commits after a simulated power cut on Linux ext4, added regression tests and fixed how local writes and new table directories are synced.
- [Rust io-uring · merged #402](https://github.com/tokio-rs/io-uring/pull/402) — I implemented and tested offset and length support for syncing a byte range. Released in v0.7.14.

## Personal projects

- [Flowguard](https://github.com/RajaBabu15/flowguard) — A Python API for support tickets. Idempotency keys prevent duplicate submissions. Workers can reclaim abandoned work after a lease expires. Reviewers can override a model decision without losing the original.
- [Fiber scheduler](https://github.com/RajaBabu15/work-stealing-fiber-runtime) — A C++20 runtime with work stealing and an ARM64 context switch written in assembly. An isolated Apple M4 microbenchmark measured 12.3–13.0 ns per one-way switch.
- [InferMesh](https://github.com/RajaBabu15/infermesh) — A gateway for llama.cpp. I compared prefix routing with load-based routing on four local engines and tested worker failures separately with simulated upstreams. [Benchmark setup and results](https://github.com/RajaBabu15/infermesh/blob/main/docs/benchmarks.md)
