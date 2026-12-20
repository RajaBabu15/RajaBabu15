# Raja Babu

I build Python services for clinical data integration at Qure.ai. I previously worked on gift card payments as an SDE intern at Amazon India.

My open-source work focuses on what happens when a write, a request or a worker fails.

## Linux I/O and storage

- [Delta Lake in Rust · merged #5153](https://github.com/delta-io/delta-rs/pull/5153) — I reproduced lost commits after a simulated power cut on Linux ext4, added regression tests and fixed how local writes and new table directories are synced.
- [Rust io-uring · merged #402](https://github.com/tokio-rs/io-uring/pull/402) — I implemented and tested offset and length support for syncing a byte range. Released in v0.7.14.

## Personal projects

- [Flowguard](https://github.com/RajaBabu15/flowguard) — A Python ticket queue backed by SQLite or PostgreSQL. The [six-worker drill](https://github.com/RajaBabu15/flowguard/blob/51ece8b/examples/queue_race.py) holds the oldest ticket under a lock, races duplicate submissions and checks that a stale worker cannot commit after reassignment. A [synthetic FHIR R4 example](https://github.com/RajaBabu15/flowguard/blob/51ece8b/examples/fhir_replay.py) checks references across duplicate and out-of-order records.
- [Fiber scheduler](https://github.com/RajaBabu15/work-stealing-fiber-runtime) — A C++20 runtime with work stealing and an ARM64 context switch written in assembly. I changed how a stealing thread observes a growing deque and checked every item ID. [Raw measurements](https://github.com/RajaBabu15/work-stealing-fiber-runtime/blob/2523155/deque.csv) compare throughput and successful steal latency against a mutex queue with 1, 2, 4 and 8 consumers.
- [InferMesh](https://github.com/RajaBabu15/infermesh) — An inference gateway with a React and TypeScript dashboard. I stopped and restored a simulated worker and checked that the gateway and Prometheus agreed on the available circuit count. [Outage and Redis replay data](https://github.com/RajaBabu15/infermesh/blob/21add13/docs/relay.jsonl).
