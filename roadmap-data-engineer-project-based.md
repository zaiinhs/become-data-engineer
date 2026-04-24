# Roadmap Belajar Data Engineer (Pemula -> Mahir) dengan Pendekatan Project

Dokumen ini dirancang untuk kamu yang ingin belajar Data Engineering secara praktis melalui project nyata, bukan hanya teori.

## Cara Pakai Roadmap Ini

- Fokus utama: **70% project, 30% teori**.
- Setiap fase punya:
  - skill yang dipelajari,
  - project inti,
  - output portofolio,
  - indikator naik level.
- Gunakan data publik (Kaggle, NYC Taxi, e-commerce sample, GitHub Archive, dsb.).

## Gambaran Level

1. **Pemula (0-2 bulan):** fondasi SQL, Python, database, Git, Linux.
2. **Junior (3-5 bulan):** ETL/ELT pipeline, data warehouse, orchestration dasar.
3. **Menengah (6-8 bulan):** batch + streaming, data quality, CI/CD, cloud.
4. **Mahir (9-12+ bulan):** arsitektur production-grade, observability, cost/security, capstone end-to-end.

```mermaid
flowchart LR
    A[Pemula 0-2 bulan\nSQL Python DB Git Linux] --> B[Junior 3-5 bulan\nETL ELT DWH Airflow]
    B --> C[Menengah 6-8 bulan\nStreaming DQ CI/CD Cloud]
    C --> D[Mahir 9-12+ bulan\nArchitecture Observability Governance]
```

---

## Fase 1 - Fondasi Data Engineering (0-2 Bulan)

### Target Skill

- SQL: `SELECT`, `JOIN`, `GROUP BY`, window function, CTE.
- Python untuk data pipeline: `pandas`, `requests`, file I/O, fungsi modular.
- Database relasional: PostgreSQL/MySQL dasar.
- Tools kerja: Git/GitHub, Linux CLI, Docker dasar.

### Project 1: Data Cleaning + Mart Sederhana

**Kasus:** data transaksi e-commerce mentah (CSV) banyak duplikasi/null.

**Yang dikerjakan:**

1. Ambil dataset mentah.
2. Bersihkan data dengan Python.
3. Load ke PostgreSQL.
4. Buat tabel fakta + dimensi sederhana.
5. Tulis 10 query KPI bisnis (revenue, repeat customer, AOV).

**Output portofolio:**

- Repo berisi struktur project (`src`, `sql`, `data`, `docs`).
- `README` berisi arsitektur sederhana dan cara menjalankan.
- SQL KPI report.

### Project 2: API to Database Pipeline

**Kasus:** tarik data dari public API (cuaca, crypto, transport).

**Yang dikerjakan:**

- Extract data API per interval.
- Simpan raw JSON dan tabel terstruktur.
- Buat logging sederhana (success/fail).

**Naik level jika:**

- Bisa jelaskan alur data dari source sampai tabel analitik.
- Bisa debugging error ingestion tanpa copy-paste solusi.

---

## Fase 2 - Bangun Pipeline yang Rapi (3-5 Bulan)

### Target Skill

- Data modeling: star schema, granularitas data, partitioning dasar.
- ETL/ELT design pattern.
- Orchestration: Apache Airflow (DAG, task dependency, retry).
- Data warehouse: BigQuery/Redshift/Snowflake konsep inti.

### Project 3: Batch Pipeline Harian (Airflow + DWH)

**Kasus:** dashboard harian untuk tim bisnis.

**Yang dikerjakan:**

1. Ingest data dari 2 sumber (database + API/CSV).
2. Transform dengan SQL (staging -> mart).
3. Jadwalkan di Airflow (harian).
4. Simpan ke data warehouse.
5. Buat data contract sederhana (nama kolom, tipe, SLA refresh).

**Output portofolio:**

- Diagram arsitektur pipeline.
- DAG Airflow berjalan lokal (Docker Compose).
- Dokumentasi model tabel dan data dictionary.

```mermaid
flowchart LR
    S1[(Source DB)] --> STG[Staging]
    S2[(API/CSV)] --> STG
    STG --> TR[Transform SQL]
    TR --> DWH[(Data Warehouse)]
    DWH --> BI[Dashboard BI]
    AF[Airflow DAG] -. schedule .-> STG
    AF -. orchestrate .-> TR
```

### Project 4: Analytics Layer + BI

**Kasus:** tim bisnis butuh dashboard metrik utama.

**Yang dikerjakan:**

- Buat model analitik final (fact/dim/aggregate table).
- Hubungkan ke BI tool (Looker Studio/Metabase/Power BI).
- Definisikan 5 metrik dengan definisi baku.

**Naik level jika:**

- Pipeline jalan otomatis dan idempotent.
- Perubahan schema sumber bisa ditangani dengan aman.

---

## Fase 3 - Production Mindset (6-8 Bulan)

### Target Skill

- Streaming fundamentals: event, consumer group, checkpoint.
- Data quality testing: null check, uniqueness, freshness, referential integrity.
- CI/CD untuk pipeline.
- Cloud deployment (pilih satu cloud utama: AWS/GCP/Azure).

### Project 5: Real-Time + Batch Hybrid Pipeline

**Kasus:** monitoring transaksi near real-time + laporan harian.

**Yang dikerjakan:**

1. Simulasikan event stream (Kafka/PubSub/Event Hubs).
2. Proses agregasi near real-time.
3. Gabungkan dengan batch untuk laporan final.
4. Implement data quality checks otomatis.

**Output portofolio:**

- Arsitektur lambda/kappa versi sederhana.
- Tabel monitoring kualitas data.
- Alert dasar (misalnya ketika freshness terlambat).

```mermaid
flowchart LR
    E[Event Stream] --> RT[Stream Processing]
    R[(Raw Storage)] --> BT[Batch Processing]
    RT --> CUR[(Curated Layer)]
    BT --> CUR
    CUR --> SRV[(Serving Layer)]
    SRV --> DASH[Ops + Business Dashboard]
    DQ[Data Quality Checks] -. validate .-> CUR
    DQ -. alert .-> DASH
```

### Project 6: CI/CD Pipeline Data

**Yang dikerjakan:**

- Linting SQL/Python.
- Unit test transform logic.
- Deploy DAG/job otomatis via GitHub Actions/GitLab CI.

**Naik level jika:**

- Bisa menjelaskan trade-off batch vs streaming.
- Bisa melakukan release pipeline dengan risiko minimal.

---

## Fase 4 - Mahir dan Siap Industri (9-12+ Bulan)

### Target Skill

- Arsitektur skala besar: reliability, scalability, fault tolerance.
- Observability: metrics, logs, lineage, SLA/SLO.
- Data governance: security, PII masking, access control, audit.
- Optimasi biaya dan performa query/storage.

### Project 7 (Capstone): End-to-End Data Platform

**Kasus:** platform data untuk perusahaan digital fiktif.

**Ruang lingkup minimal:**

1. Multi-source ingestion (app DB + event stream + third-party API).
2. Lakehouse/warehouse layer (raw, curated, serving).
3. Batch + streaming pipeline.
4. Data quality framework.
5. Dashboard eksekutif + dashboard operasional data platform.
6. CI/CD, monitoring, dan incident runbook.

```mermaid
flowchart TD
    subgraph Sources
      APP[(App Database)]
      EVT[(Event Stream)]
      API[(3rd Party API)]
    end

    subgraph Platform
      ING[Ingestion Layer]
      RAW[(Raw Layer)]
      CUR[(Curated Layer)]
      SRV[(Serving Layer)]
      ORCH[Orchestration\nAirflow/Composer]
      DQ[Data Quality]
      OBS[Monitoring + Alerting]
      CICD[CI/CD]
    end

    subgraph Consumption
      BI[BI Dashboard]
      DS[Data Science/ML]
      REV[Reverse ETL/Apps]
    end

    APP --> ING
    EVT --> ING
    API --> ING
    ING --> RAW --> CUR --> SRV
    SRV --> BI
    SRV --> DS
    SRV --> REV
    ORCH -. orchestrate .-> ING
    ORCH -. orchestrate .-> CUR
    DQ -. validate .-> CUR
    OBS -. monitor .-> ING
    OBS -. monitor .-> SRV
    CICD -. deploy .-> ORCH
```

**Output portofolio premium:**

- Repo modular + dokumentasi arsitektur yang jelas.
- Demo video 5-10 menit (opsional tapi sangat kuat).
- Studi kasus: keputusan desain dan trade-off.

**Sudah mahir jika:**

- Bisa desain sistem data dari nol sesuai kebutuhan bisnis.
- Bisa estimasi bottleneck biaya/performa dan memberi opsi solusi.
- Bisa memimpin iterasi perbaikan pipeline secara terukur.

---

## Stack Belajar yang Direkomendasikan

### Wajib

- SQL
- Python
- PostgreSQL
- Git + Linux
- Docker

### Menengah

- Airflow
- dbt (opsional tapi sangat direkomendasikan)
- Data Warehouse (BigQuery/Redshift/Snowflake)
- BI tool (Metabase/Looker Studio/Power BI)

### Lanjutan

- Kafka/PubSub/Event Hubs
- Spark/Dataproc/Databricks
- Terraform (opsional)
- Monitoring stack (Prometheus/Grafana/Cloud-native monitoring)

## Pola Belajar Mingguan (Template)

- **Senin-Selasa:** belajar konsep + implementasi kecil.
- **Rabu-Kamis:** coding project utama.
- **Jumat:** testing, refactor, dokumentasi.
- **Sabtu:** simulasi interview + review materi.
- **Minggu:** buffer, evaluasi progres, rencana minggu berikutnya.

Target waktu ideal: **10-15 jam/minggu** konsisten.

## Checklist Portofolio untuk Melamar Kerja

- Minimal 3 repo project data engineering yang benar-benar jalan.
- Setiap repo punya arsitektur diagram dan instruksi run yang jelas.
- Ada bukti orchestration + data quality + monitoring (minimal basic).
- Ada satu capstone end-to-end yang mendekati skenario production.

## Integrasi Sertifikasi (Opsional tapi Strategis)

- Setelah Fase 2: mulai persiapan **Google Cloud Professional Data Engineer**.
- Setelah Fase 3: lanjut **Azure Data Engineer Associate** atau **AWS Data Analytics - Specialty** sesuai target kerja.
- Gunakan project roadmap ini sebagai bahan studi kasus saat belajar sertifikasi.

## Penutup

Kunci utama bukan menghafal tool, tetapi membangun kebiasaan **mendesain, membangun, menguji, mengoperasikan, dan memperbaiki** pipeline data secara berulang. Dengan pendekatan project seperti ini, kamu akan naik level lebih cepat dan portofolio kamu lebih kuat untuk kebutuhan industri.
