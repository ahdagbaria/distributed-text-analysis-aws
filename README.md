# Distributed Text Analysis on AWS

A distributed NLP processing system built on AWS using EC2, S3, and SQS. The system analyzes text files in parallel using a scalable manager-worker architecture.

**Authors:** Ahd Agbaria, Mahmood Jbareen

---

## Architecture
- **Local App** uploads input tasks to S3 and waits for results
- **Manager (EC2)** splits jobs, scales workers dynamically, and generates HTML summaries
- **Workers (EC2)** process files using Stanford NLP and upload results to S3

Communication is fully queue-based using 4 SQS queues, making the system scalable and fault-tolerant. Worker crashes are handled automatically via SQS visibility timeouts — unfinished tasks become visible again and another worker picks them up.

---

## Features
- Parallel NLP processing (POS / Constituency / Dependency parsing)
- Dynamic worker scaling
- Fault tolerance using SQS visibility timeouts
- Distributed manager-worker architecture
- HTML summary generation

---

## How to run it

Needs an AWS account with EC2/S3/SQS access and AWS CLI configured.

```bash
# Build all three modules
cd local-app && mvn package
cd ../manager && mvn package
cd ../worker && mvn package

# Upload Manager + Worker JARs to your S3 bucket
# (user-data scripts pull from there when EC2 instances boot)

# Run
java -jar local-app/target/local-app-1.0.0-SNAPSHOT.jar input.txt output.html 10 [terminate]
```

Input format — one task per line, tab-separated:
```
POS	https://www.gutenberg.org/files/1661/1661-0.txt
DEPENDENCY	https://example.com/sample.txt
```

---

## What I implemented

- Built all three components in Java using AWS SDK v2
- Designed the queue topology and dynamic worker scaling
- Implemented HTML summary generation
- Added fault-tolerance mechanisms:
  - SQS visibility timeouts
  - duplicate detection
  - graceful termination
- Tested on multi-MB Project Gutenberg texts:
  - POS tagging completes in seconds
  - Dependency parsing on a 1MB file takes ~20 minutes
