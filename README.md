NIBM Data Engineering — Lab 03



Incremental Ingestion and Change Data Capture



1\. Project Overview



This project implements an incremental data ingestion pipeline and Change Data Capture (CDC) workflow using PostgreSQL, Python, and dbt.



The project uses bundled synthetic NYC taxi CSV fixtures covering three months, including a corrected January dataset.



A fresh nyc\_taxi\_lab03 PostgreSQL database is used.



2\. Technologies Used



Python



PostgreSQL



dbt



uv package manager



SQL



Git and GitHub



3\. Environment Setup



Copy .env.example to .env and configure the PostgreSQL credentials.



Create the nyc\_taxi\_lab03 database.



Install dependencies:



uv sync --project etl

uv sync --project dbt



Initialize the project:



uv run --project etl python etl/cli.py setup



4\. Incremental Ingestion



The ingestion pipeline implements three decision outcomes:



LOAD: Loads a source month that has not previously been processed.



SKIP: Skips an unchanged source file using checksum comparison.



REPLACE: Replaces previously loaded monthly data when the source changes or a forced reload is requested.



The pipeline supports inclusive monthly ranges and stops processing when an error occurs.



5\. Atomic Monthly Replacement



Monthly ingestion is performed within a database transaction.



The implementation:



Deletes existing records for the selected source month.



Inserts cleaned records.



Verifies the inserted row count.



Updates the successful ingestion ledger.



Rolls back changes when an error occurs.



The ingestion failure ledger records unsuccessful attempts separately.



6\. Idempotency and Failure Recovery



Checksum comparison prevents unnecessary reprocessing of unchanged files.



A corrected January fixture is used to demonstrate monthly replacement.



Failure injection tests verify that an unsuccessful replacement does not destroy previously committed data.



A subsequent successful retry replaces the previous monthly records.



7\. dbt Reconciliation



The supplied dbt project is used to transform and reconcile the ingested taxi data.



The implementation verifies consistency between raw data, analytical fact tables, and reporting models.



8\. Change Data Capture (CDC)



The CDC demonstration uses PostgreSQL tables and triggers to capture customer changes.



Supported operations:



INSERT



UPDATE



DELETE



The CDC applier processes events in event-ID order and maintains a checkpoint.



The implementation uses transactional processing to ensure that customer changes and checkpoint updates are committed together.



Additional exercises demonstrate rollback, replay, and source-to-target reconciliation.



9\. Expected Final Dataset



After successful processing of all three sample months and the corrected January fixture:



Metric



Expected Result



Total trips



6



Total fare amount



103.00



10\. CDC Expected Final State



Customer ID



City



101



Colombo



102



Matara



104



Negombo



Expected final CDC checkpoint: 6.



11\. Testing



Run the Python unit tests:



uv run --project etl python -m unittest discover -s tests -p "test\_\*.py"



Run the dbt build:



cd dbt

uv run --env-file ../.env dbt build --profiles-dir .



The final implementation should pass the provided unit tests, dbt tests, ingestion recovery exercises, and CDC reconciliation exercises.



12\. Repository



GitHub Repository:



https://github.com/jayson88xyz-svg/-nyc-taxi-lab03



13\. Notes



The project uses synthetic sample data.



No real TLC dataset download is required.



Working cache files and credentials must not be committed.



The CDC demonstration assumes sequential source transactions and a single consumer.



The optional integration script requires a separate nyc\_taxi\_lab03\_test database.

