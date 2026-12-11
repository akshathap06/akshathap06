# Akshat Thapliyal

**Software engineer · Python, C++, Java.** I build data-heavy systems that stay fast and correct in production: crash-safe payment services, a lock-free C++20 pipeline, healthcare ETL, and LLM agents deployed for Coca-Cola and Johnson & Johnson.

B.S. Computer Science + B.S. Applied Mathematics, Florida State University · Dec 2027 · Major GPA 3.7 · U.S. Citizen, DoD security clearance  
**Open to Summer 2027 internships in software engineering, data science and forward-deployed engineering.**

[Portfolio](https://akshathap06.github.io/) · [LinkedIn](https://www.linkedin.com/in/akshat-thapliyal-64b875279/) · [MusiStash](https://musistash.com/) · [Email](mailto:Akshathapliyal27@gmail.com)

---

## Experience

**Software Engineering Intern · ASRC (U.S. Space Force, SpaceX Starship Mission Support)** · *Jun – Aug 2026*
- Cut data migration time 65% across 250+ GB with an AWS DataSync-to-S3 pipeline and Python integrity checks on every file
- Raised file-transfer throughput 32% with a multithreaded **C++** benchmark across 24 workload configurations
- Eliminated 40 hours/month of manual work with **Python** form automation (85% faster processing)

**Data Science Intern · Johnson & Johnson** · *Jan – Apr 2026*
- Cut ETL latency 35% over 50K+ healthcare records from 12 regions with **SQL** and **Python** (composite indexes, NumPy vectorization)
- Improved early risk detection 22% across 800+ patients with a real-time telemetry pipeline and multivariate anomaly detection
- Reduced patient wait time 40% for 1,200+ telehealth patients with async REST scheduling

**Data Science Intern · Sorba AI** · *May – Aug 2025*
- Automated 15+ diagnostic workflows for Coca-Cola and Johnson & Johnson with LLM agents in **Python**, FastAPI and Model Context Protocol (MCP)
- Sustained 2,000+ MQTT sensor events/sec with a thread-safe producer-consumer pipeline
- Cut P99 latency 38% (+45% throughput) by moving hot paths from Python to **C++** via pybind11

## Featured projects

| Project | Highlights | Stack |
| --- | --- | --- |
| **[Ledgerline](https://github.com/akshathap06/ledgerline)** · [chaos lab](https://akshathap06.github.io/ledgerline/) | Double-entry payments ledger that moves money exactly once: a crash-safe saga (hold → FX quote over gRPC → capture → settle) with per-step idempotency keys, Postgres-enforced invariants, a Debezium outbox and a Kafka Streams reconciler. CI kills containers and Kubernetes pods mid-flight: 0¢ lost across 952 payments; 419 transfers/s at p99 244 ms | Java 21, Spring Boot, PostgreSQL, Kafka Streams, Debezium, gRPC, Kubernetes, Terraform |
| **[Low-Latency Data Engine](https://github.com/akshathap06/Low-Latency-Trading-Simulator)** · [live demo](https://akshathap06.github.io/Low-Latency-Trading-Simulator/) | 4-stage market-data → strategy → execution → P&L pipeline on lock-free SPSC ring buffers. 5M events/s over 10M events at 220 ns p50, up to 11.7M events/s, 32 benchmarked configurations; bit-identical to a single-threaded reference and clean under ThreadSanitizer and ASan/UBSan in CI | C++20, atomics, WebAssembly, CMake, GitHub Actions |
| **[MusiStash](https://github.com/akshathap06/MusiStash_WEBSITE)** | Artist-intelligence platform with 5.5K+ users and 900+ daily visits: Python FastAPI gateway with Redis caching over PostgreSQL and a C++20 audio-analysis service scoring 50K+ artists from 1M+ data points | Python, FastAPI, C++20, React, TypeScript, PostgreSQL, Redis |
| **[Stock Research Dashboard](https://github.com/akshathap06/Stock_Research)** | Live prices, volatility, beta, news and LLM summaries for any list of tickers | Python, pandas, Streamlit, OpenAI |
| **[PickUp](https://github.com/akshathap06/Pickup)** | Ride-share app: an atomic PostgreSQL function guarantees exactly one driver per ride; a trigger enforces the ride lifecycle | React Native, TypeScript, Supabase, PostgreSQL |

## Technical skills

**Languages:** Python · C++ · Java · SQL · TypeScript · JavaScript · C · Bash  
**Data & ML:** pandas · NumPy · scikit-learn · XGBoost · LightGBM · PyTorch · ETL pipelines · LLM agents · MCP · RAG · vector search  
**Backend & systems:** FastAPI · Spring Boot · REST · gRPC · Kafka · Kafka Streams · Debezium · PostgreSQL · Redis · multithreading · lock-free data structures · pybind11  
**Cloud & DevOps:** AWS (S3, DataSync) · Docker · Kubernetes · Helm · Terraform · GitHub Actions · Linux · Git · CMake · pytest · JUnit  
**Frontend & mobile:** React · React Native (Expo) · Tailwind

**Leadership:** E-Board member, Code Education Club at FSU, leading data structures and algorithms workshops.
