# Akshat Thapliyal

**Software engineer building low-latency systems, crash-safe distributed systems, and production AI agents.**  
B.S. Computer Science + B.S. Applied Mathematics, Florida State University (GPA 3.8) · Active DoD Security Clearance · Open to Summer 2027 internships

[Portfolio](https://akshathap06.github.io/) · [LinkedIn](https://www.linkedin.com/in/akshat-thapliyal-64b875279/) · [MusiStash](https://musistash.com/) · [Email](mailto:Akshathapliyal27@gmail.com)

---

## Experience

**Software Engineering Intern · ASRC (U.S. Space Force, SpaceX Starship Mission Support)** · *Jun – Aug 2026*  
Cut data migration time 65% across 250+ GB with an AWS DataSync-to-S3 pipeline, raised file-transfer throughput 32% with a multithreaded C++ benchmark across 24 workload configurations, and eliminated 40 hours/month of manual work with Python form automation (85% faster processing).

**Data Science Intern · Johnson & Johnson** · *Jan – Apr 2026*  
Reduced patient wait time 40% for 1,200+ telehealth patients with async REST scheduling, cut ETL latency 35% over 50K+ healthcare records from 12 regions, and improved early risk detection 22% across 800+ patients with a real-time telemetry pipeline.

**Data Science Intern · Sorba AI** · *May – Aug 2025*  
Built LLM agents with FastAPI and Model Context Protocol (MCP) that automate 15+ diagnostic workflows for Coca-Cola and Johnson & Johnson, sustained 2,000+ events/sec of MQTT telemetry, and cut P99 latency 38% (+45% throughput) by moving hot paths to C++ via pybind11.

**Founder & Software Engineer · [MusiStash](https://musistash.com/)** · *Mar 2022 – Present*  
Artist intelligence platform with 5.5K+ users and 900+ daily visits, scoring 50K+ artists from 1M+ data points; cut data acquisition latency 42% across 5+ music APIs.

## Featured projects

| Project | Highlights | Stack |
| --- | --- | --- |
| **[Ledgerline](https://github.com/akshathap06/ledgerline)** · [chaos lab](https://akshathap06.github.io/ledgerline/) | Double-entry payments ledger that moves money exactly once: a crash-safe saga (hold → FX quote over gRPC → capture → settle) with idempotency keys per step, Postgres-enforced invariants, a Debezium outbox and a Kafka Streams reconciler. CI kills containers and Kubernetes pods mid-flight: 0¢ lost across 952 payments; 419 transfers/s at p99 244 ms | Java 21, Spring Boot 4, PostgreSQL, Kafka Streams, Debezium, gRPC, Kubernetes, Terraform |
| **[Low-Latency Data Engine](https://github.com/akshathap06/Low-Latency-Trading-Simulator)** | 4-stage market-data → strategy → execution → P&L pipeline on lock-free SPSC ring buffers. 5M+ events/sec at 250 ns median latency, 10M+ events with sub-microsecond P99, benchmarked across 32 workload configurations and a 1M-message ordering test in CI | C++20, atomics, CMake, CI |
| **[MusiStash](https://github.com/akshathap06/MusiStash_WEBSITE)** | Artist intelligence platform: FastAPI gateway with Redis caching in front of a C++20 audio-analysis service, plus async ingestion from 5+ music APIs | React, TypeScript, FastAPI, C++20, PostgreSQL, Redis |
| **[PickUp](https://github.com/akshathap06/Pickup)** | Ride-sharing app: an atomic PostgreSQL function guarantees exactly one driver per ride, a trigger enforces a 6-state ride lifecycle, and fares are priced server-side by a Deno Edge Function on Mapbox routes | React Native, TypeScript, Supabase, PostgreSQL |
| **[MusiStash Mobile](https://github.com/akshathap06/MusiStash-Mobile_dev)** | iOS app with 41 screens, including a Robinhood-style paper-trading portfolio with a scrubbable chart | React Native, Expo, TypeScript, Supabase |
| **[Stock Research Dashboard](https://github.com/akshathap06/Stock_Research)** | Research tool combining live prices, risk metrics, news, and LLM summaries | Python, Streamlit, pandas, OpenAI |

## Technical skills

**Languages:** Java · Python · C/C++ · TypeScript · JavaScript · SQL · Bash  
**Systems & backend:** Spring Boot · gRPC · Kafka Streams · Debezium (CDC) · FastAPI · Node.js · REST · WebSockets · Kafka · multithreading · lock-free data structures · PostgreSQL · Redis · Supabase  
**Cloud & DevOps:** AWS (S3, DataSync) · GCP · Docker · Kubernetes · Helm · Terraform · Prometheus/Grafana · Jenkins · GitHub Actions · Datadog · Linux · CMake  
**AI / ML:** LLM agents · MCP · scikit-learn · XGBoost · LightGBM · pandas · NumPy  
**Frontend & mobile:** React · React Native (Expo) · Tailwind
