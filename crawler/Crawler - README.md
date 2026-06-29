## Project Structure
```
Root/
├── crawler/
│   ├── scrpit/           # Scripts, seeds.txt, blacklisted-urls.txt
│   ├── jar/              # crawler.jar, job-*.jar, __worker*.jar
│   ├── logs/
│   └── timestemp/
├── data/                 # KVS data (only folder in root)
├── build/                # Compiled classes
└── src/                  # Source code
```

## To Start

### 1. Build the Project

```bash
bash crawler/scrpit/build.sh
```
This will:
- Clean old build artifacts
- Compile all Java sources from `src/` to `build/`
- Create `crawler.jar` in `crawler/jar/` directory

### 2. Start All Services
```bash
bash crawler/scrpit/restart-all-services.sh
````
This starts:
- **KVS Coordinator** on port 8000
- **5 KVS Workers** on ports 8001-8005
- **Flame Coordinator** on port 9000
- **5 Flame Workers** on ports 9001-9005

All logs are saved to `crawler/logs/` directory.
All data is stored in the `data/` directory (in project root).

### 3. Run the Crawler

```bash
bash crawler/scrpit/run-crawler.sh https://www.cis.upenn.edu/ https://www.example.com/
```
or
```bash
bash crawler/scrpit/run-crawler.sh -f seeds.txt
```

The `seeds.txt` file should be in `crawler/scrpit/` directory with one URL per line:
```
https://www.cis.upenn.edu/
https://www.example.com/
https://www.another-site.com/
```


### 4. Check Progress
```bash
bash crawler/scrpit/check-progress.sh
```
This displays:
- Overall stats (from original start time)
- Session stats (from current session start)
- Pages crawled
- Unique content count
- Overall crawl rate (pages/minute)
- Session crawl rate (pages/minute)

### 5. Stop All Services

```bash
bash crawler/scrpit/kill-all-services.sh
```

**Note:** The crawler automatically:
- Saves checkpoints to resume crawling
- Tracks session and overall crawl statistics
- Stores timestamps in `crawler/timestemp/`
- Writes blacklisted URLs to `crawler/scrpit/blacklisted-urls.txt`

### 6. Indexing and PageRank

*** Note the Indexer and PageRank classes are not inside the JAR that the Flame system which is the reason of this command (need to update the build.sh file)

```bash
jar uf crawler/jar/crawler.jar \
  -C build cis5550/jobs/Indexer.class \
  -C build cis5550/jobs/PageRank.class \
  -C build cis5550/jobs/ClearTables.class
  ```

(double check if class files exist)
```bash
jar tf crawler/jar/crawler.jar | grep jobs` 
```
bash crawler/scrpit/build.sh

bash crawler/scrpit/kill-all-services.sh  

bash crawler/scrpit/restart-all-services.sh  

bash crawler/scrpit/run-crawler.sh https://www.indiatimes.com

Run the indexing job

java -Dhttp.keepAlive=false -cp build cis5550.flame.FlameSubmit localhost:9000 crawler/jar/crawler.jar cis5550.jobs.Indexer

Run the pageranking job

java -Dhttp.keepAlive=false -cp build cis5550.flame.FlameSubmit localhost:9000 crawler/jar/crawler.jar cis5550.jobs.PageRank 0.001
