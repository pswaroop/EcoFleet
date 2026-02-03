## The Architecture (Corporate Standard)

We will use the Medallion Architecture (Bronze → Silver → Gold) powered by Delta Lake.

Bronze (Raw): Landing zone for messy, raw JSON/CSV data.

Silver (Refined): Cleaned, deduplicated, and enriched data. Key Concept: Slowly Changing Dimensions (SCD Type 2) for tracking driver history.

Gold (Aggregated): Business-level tables (e.g., DailyGreenScore) optimized for reading.

## Tech Stack

Language: Python 3.9+

Engine: PySpark 3.x (Spark SQL & Structured Streaming)

Storage Format: Delta Lake (Crucial for ACID transactions)

Orchestration: Airflow (conceptually) or a simple Make/Script runner

DevOps: Docker, Pytest, GitHub Actions
