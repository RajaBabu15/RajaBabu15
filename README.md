# Raja Babu

I build Python services for clinical data integration at Qure.ai. I previously worked on gift card payments as an SDE intern at Amazon India.

My open-source work focuses on what happens when a write, a request or a worker fails.

## Linux I/O and storage

- [Delta Lake in Rust · merged #5153](https://github.com/delta-io/delta-rs/pull/5153) — I reproduced lost commits after a simulated power cut on Linux ext4, added regression tests and fixed how local writes and new table directories are synced.
- [liburing · merged #1709](https://github.com/axboe/liburing/pull/1709) — I wrote the C regression test for a lost wakeup in `io_uring`: a cancelled accept could leave another one waiting forever. The test fails on Linux 7.4 and passes with Jens Axboe's kernel fix.
- [Rust io-uring · merged #402](https://github.com/tokio-rs/io-uring/pull/402) — I implemented and tested offset and length support for syncing a byte range. Released in v0.7.14.

## Low-latency messaging

- [Aeron · merged #2329](https://github.com/aeron-io/aeron/pull/2329) — I found and fixed a bug in the C media driver where the port counter could overflow when a wildcard range ends at 65535. Both new tests fail without the fix.

## Personal projects

- [Flowguard](https://github.com/RajaBabu15/flowguard) — I built a PostgreSQL and SQLite ticket queue and [raced six workers](https://github.com/RajaBabu15/flowguard/blob/25973a6/examples/queue_race.py) to check that a worker with an expired, reassigned lease cannot commit. With 30,000 completed tickets and three pending, a partial index reduced [shared buffer hits](https://github.com/RajaBabu15/flowguard/blob/25973a6/docs/queue-plan.json) from 445 to 3 in a local PostgreSQL run. Dropping it restored 445. A separate [synthetic FHIR R4 example](https://github.com/RajaBabu15/flowguard/blob/25973a6/examples/fhir_replay.py) checks references after reopening the database between deliveries.
- [Fiber scheduler](https://github.com/RajaBabu15/work-stealing-fiber-runtime) — I fixed x86-64 stack alignment and preserved floating-point settings across C++20 fiber switches. I checked rounding modes on macOS ARM64 and [Linux x86-64](https://github.com/RajaBabu15/work-stealing-fiber-runtime/actions/runs/50821406618). [Raw measurements](https://github.com/RajaBabu15/work-stealing-fiber-runtime/blob/2523155/deque.csv) compare work stealing with a mutex queue across 1, 2, 4 and 8 consumers.
- [InferMesh](https://github.com/RajaBabu15/infermesh) — I limited concurrent requests per credential within a gateway process and [checked that cancellation releases a streaming slot](https://github.com/RajaBabu15/infermesh/actions/runs/50821590309). A React and TypeScript dashboard follows gateway health. [Outage and Redis replay data](https://github.com/RajaBabu15/infermesh/blob/21add13/docs/relay.jsonl) show what happened when a simulated worker stopped.
