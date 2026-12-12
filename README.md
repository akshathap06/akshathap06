# Akshat Thapliyal

CS and Applied Math student at Florida State (graduating Dec 2027). I like systems work where speed and correctness both matter: payment ledgers that can't lose a cent, lock-free C++ pipelines, and data pipelines that have to keep up with live traffic.

U.S. Citizen, active DoD security clearance. **Looking for Summer 2027 software engineering internships.**

[Portfolio](https://akshathap06.github.io/) · [LinkedIn](https://www.linkedin.com/in/akshat-thapliyal-64b875279/) · [MusiStash](https://musistash.com/) · [Email](mailto:Akshathapliyal27@gmail.com)

---

## Experience

**Software Engineering Intern · ASRC Federal (U.S. Space Force launch support, SpaceX Starship)** · *Jun – Aug 2026*
- Moved 250+ GB of on-premises file shares into AWS S3 with a DataSync pipeline and a Python checksum check on every file before cutover
- Wrote a multithreaded **C++** benchmark for file I/O and network latency across 24 workload configurations; fixing the slowest stages raised throughput 32%
- Automated three Air Force forms in **Python** (JSON in, PDF out, routed for sign-off), saving about 40 hours of work a month

**Data Science Intern · Johnson & Johnson** · *Jan – Apr 2026*
- Built async REST endpoints and transactional appointment booking for a telehealth app serving 1,200+ patients
- Cut ETL run time 35% on 50K+ patient records with composite indexes, query-plan fixes and NumPy vectorization

**Data Science Intern · Sorba AI** · *May – Aug 2025*
- Rewrote the slowest routines of a Python sensor service as **C++** extensions via pybind11, cutting P99 latency 38%
- Built a thread-safe MQTT ingestion pipeline with bounded queues handling 2,000+ sensor events/sec
- Built LLM agents in **Python** and FastAPI that act through Model Context Protocol (MCP) tools for industrial diagnostic workflows

## Projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[Ledgerline](https://github.com/akshathap06/ledgerline)** · [chaos lab](https://akshathap06.github.io/ledgerline/) | Double-entry payments ledger that moves money exactly once: a saga (hold → FX quote over gRPC → capture → settle) with idempotency keys, Postgres-enforced invariants and a Kafka Streams reconciler. CI kills containers and pods mid-flight and checks that no money is lost. | Java 21, Spring Boot, PostgreSQL, Kafka, gRPC, Kubernetes |
| **[Low-Latency Data Engine](https://github.com/akshathap06/Low-Latency-Trading-Simulator)** · [live demo](https://akshathap06.github.io/Low-Latency-Trading-Simulator/) | 4-stage market-data → strategy → execution → P&L pipeline on lock-free SPSC ring buffers. First built Apr 2026, rewritten Dec 2026 (see its version history). Sustains 5M events/s at 220 ns median on a shared CI runner, checked under ThreadSanitizer and ASan/UBSan. | C++20, atomics, CMake, WebAssembly |
| **[MusiStash](https://github.com/akshathap06/MusiStash_WEBSITE)** | Artist-analytics platform I founded and run, with 5.5K+ users and ~900 daily visits. FastAPI back end with Redis caching over PostgreSQL, plus a C++20 audio-analysis service. | React, TypeScript, FastAPI, C++20, PostgreSQL, Redis |

## Skills

**Languages:** Python · C++ · Java · TypeScript · JavaScript · SQL · Bash
**Backend & data:** FastAPI · Spring Boot · PostgreSQL · Redis · Kafka · gRPC · REST · NumPy · pandas
**Infrastructure:** AWS (S3, DataSync) · Docker · Kubernetes · GitHub Actions · Linux · CMake · pybind11
