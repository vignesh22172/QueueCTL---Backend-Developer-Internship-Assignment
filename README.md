\# QueueCTL - Background Job Queue System



\### 🧩 Overview

QueueCTL is a CLI-based background job queue system built in \*\*Python\*\* using the standard library and \*\*SQLite\*\* for persistence.

It supports enqueueing, retries with exponential backoff, multiple workers, and a Dead Letter Queue (DLQ).



---



\### ⚙️ Tech Stack

\- Python 3.8+

\- SQLite (built-in, no external dependencies)



---



\### 🚀 Setup \& Usage



1\. Clone or download this repository.

2\. Ensure Python 3 is installed.

3\. Run the smoke test:

   ```bash

   python queuectl.py smoke-test

