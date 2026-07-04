<h1 align="center">
AskSauron
</h1>

<h3 align="center">
Distributed Processing Infrastructure + Search Engine 
<h3>

#

Developed as the capstone project for a Distributed Systems course, the AskSauron project includes a custom HTTPS web server, distributed key-value store, Apache Spark-inspired execution framework, crawler, indexing pipeline, ranking engine, and frontend — all implemented from scratch.

NOTE: Due to academic integrity requirements, a large portion of the source code is omitted.
This repository instead focuses on architecture, implementation decisions, and project outcomes.



## Preview

<p align="center">
  <img
    src="assets/AskSauron_SearchExample.gif"
    width="900"
    style="border-radius: 16px;"
  >
</p>


<p align="center">
AskSauron Homepage Search Bar
</p>

## Technologies

- Java
- Amazon EC2
- HTTPS
- Custom Distributed KVS
- Apache Spark-inspired Framework
- Consistent Hashing
- TF-IDF
- PageRank
- HTML Parsing

## Highlights

- **Custom HTTPS/1.1 Web Server**
  - Supports route registration and dynamic request handling
  - Serves static files
  - Supports up to 100 concurrent worker threads per server.

- **Distributed Key-Value Store**
  - Automatic replication for fault tolerance
  - Persistent storage across worker nodes
  - Supports dynamic cluster membership

- **Consistent Hashing**
  - Minimizes data redistribution when workers join or leave
  - Enables scalable partition management

- **Spark-Inspired Distributed Computing Framework**
  - Executes computations across multiple worker nodes
  - Provides distributed transformations and actions
  - Built entirely from scratch

- **Polite Web Crawler**
  - Parses raw HTML -> plaintext
  - Respects robots.txt directives
  - Enforces per-site request rate limits
  - Avoids duplicate crawls

- **Search Pipeline**
  - Distributed document indexing
  - Ranking and retrieval engine
  - Query serving frontend
  - Java-based search frontend responsible for query parsing and result retrieval.

- **Cloud Deployment**
  - Deployed on Amazon EC2
  - Multi-node distributed environment



## Results

| Metric | Value |
|---------|-------|
| Pages Crawled | 1,000,000+ |
| Pages Indexed | 600,000+ |
| Corpus Size | ~6GB |
| EC2 Instances | 8 Amazon EC2 |
| Total Workers | 64 |
| Peak Worker Threads | 100 per node |




## System Architecture

<p align="center">
  <img src="assets/architecture.png" width="950">
</p>

<p align="center">
  <img src="assets/architecture_2.png" width="950">
</p>

## Project Structure
```
Root/
├── crawler/
│   ├── scrpit/           # Scripts, seeds.txt, blacklisted-urls.txt
│   ├── jar/              # crawler.jar, job-*.jar, __worker*.jar
│   ├── logs/
│   └── timestemp/
├── crawler data/         # Corpus
├── data/                 # KVS data (only folder in root)
├── build/                # Compiled classes
├── lib/                  # Porter Stemmer
├── src/cis5550           # Source code
│   ├── external/
│   ├── flame/
│   ├── frontend/
│   ├── generic/
│   ├── jobs/
│   ├── kvs/
│   ├── tools/
│   └── webserver/
└── staticFiles/          # Static files for the frontend
```

## Technical Challenges


#### <ins>EXECUTION TIME CHALLENGES</ins>

Job execution time was one of the most insidious and difficult challenges to tackle, especially as it pertained to the Indexer. Before any optimization, it took roughly 35 minutes to index 1,750 pages. At that rate, it would take approximately 442 hours (roughly 18.5 days) to index 1 million pages, which was obviously unacceptable. 

As a first step, a maximum page size of 1MB was implemented to the crawler process, to ensure no massive pages were considered for indexing, and a testing corpus of 18K pages was created. Next, timestamps were created within the indexing workflow to determine which operations were dominating the job runtime. 

<p align="center">
  <img src="assets/Indexer_Times.png" width="360">
</p>

Once the major pain points were identified, several key issues became obvious and the following fixes were implemented:

- Increased the number of workers, and the maximum concurrency of each worker and coordinator. 
- Batched processes which required the same data reads to prevent repeated loads.
- 100 Hashed buckets to divide corpus into smaller, more manageable chunks. This causes more overhead and slows down the process on small datasets, but significantly improves performance at scale.
- Implemented a stop word (e.g. the, for, of, etc) filter to prevent massive index entries which would require significant read/write times.
- Implemented a limit of 2,000 pages per word entry, sorted by non-decreasing order of word frequency. 

---

#### <ins>MEMORY CHALLENGES</ins>

Once testing approached 10,000+ pages, it became apparent that memory was a large issue, with OOM exceptions frequently being thrown by workers during jobs:

- It was realized that some of the intermediate tables in distributed job executions were being held in memory. This was resolved by writing the table to disk, and then deleting once the respective processing stage was complete.
- Tables for given processing stages were consolidated into a single table when possible and then parsed out as needed, reducing the memory overhead of having many tables.
- The number of workers were increased to reduce memory load per process, and process memory limits were increased within the JVM for additional cushioning to prevent OOM exceptions.

--- 

#### <ins>PROGRESS LOSS</ins>

Because of the massive scale of the project, bugs and crashes seemed at times unavoidable. Sometimes very long jobs would be close to completion and then encounter an unexpected issue and crash, resulting in both wasted time and EC2 costs. To mitigate these losses, several crash resilient start/resume functionalities were implemented:

- **Crawler**: At 10 minute intervals, the current URL queue would be saved to disk. In the case of a crash, the issue could be rectified, and then the crawler restarted from the last checkpoint. Any already crawled pages would be checked for outgoing links which were added to the queue.
- **Indexer**: The hash bucket approach for the indexing job allowed for a natural checkpointing system. After every 10 buckets, the indexer would stop while the processed pages and completed buckets were written to disk. When the indexer resumed, the checkpoint status would be automatically detected, and indexing would resume.
- **PageRank**: At each iteration of the pagerank algorithm, the current rank state of each page was written to disk. In the case of a crash, the algorithm could simply resume from the last checkpoint state.

---

#### <ins>EC2 SSH BREAKAGE ISSUE</ins>

Once testing moved from local machines to the cloud, a new problem arose. Since job execution would take upwards of several hours, the SSH pipe between the local machine and the EC2 instance would sometimes break, causing the job to be aborted. To resolve this, [tmux](https://man7.org/linux/man-pages/man1/tmux.1.html) was introduced to the workflow. Tmux is a terminal multiplexer, which creates a new session that can be detached from the screen and continue running in the background. Prior to any job execution, a tmux session would be created which ensured that the job was tied to a session locally on the EC2. This also allowed multiple team members to open the session and monitor progress at once.




## Lessons Learned

Building AskSauron fundamentally changed how I think about large-scale systems:

Through this project I was exposed to challenges I had never encountered or considered much in coursework, including:
- memory management at scale
- workload partitioning
- fault tolerance
- debugging long-running jobs
- debugging distributed processes and data storage
- balancing throughput versus resource utilization

I was surprised to find the most difficult problems weren't algorithmic, they were operational, and they were __very__ messy.


## My Contributions

This project was completed as part of a four-person team. Each team member came to the table having already built the webserver, KVS, distributed framework, crawler, and indexer. Together we collaborated on debugging and improving the scalability of the crawler and indexer, and on the implementation of the pagerank and frontend. I contributed across every stage of the system, with particular emphasis on indexing performance, distributed execution, and cloud deployment. 
