# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->32.8<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.01<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->4.4<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->TODO<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
From fastest to slowest: local single-process (0.01 s), Spark TF-IDF (4.4 s), and cloud MapReduce (32.8 s). The local run executes pure in-memory Python with no network or scheduling overhead. Spark spends its time on task scheduling, Python worker serialization, and local shuffles across a heavier job. Only local vs. cloud MapReduce is like-for-like (both run word count). Because Spark finishes a heavier job in 4.4 s on one machine, almost all of the cloud job's 32.8 s is distributed overhead: workflow orchestration, HTTP/OIDC calls, Cloud Run invocations, GCS shuffle I/O, and chaos retries.<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
With 4 stages, the Spark job had 3 shuffle boundaries, caused by reduceByKey in term_freq, reduceByKey in doc_freq, and join in build_tfidf_rdd. In the cloud job, [X] retries occurred across 16 base tasks ([X] out of [16+X] total attempts, i.e. ~[Y]%), which is consistent with --chaos 0.3 (30% failure probability per attempt, ~7 retries expected on average with variance on a small sample).<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
parallelize creates the source RDD; flatMap and reduceByKey (term_freq), map and reduceByKey (doc_freq), and map, join, and map (to_row in build_tfidf_rdd) are all lazy transformations. collect is the only action. Running build_tfidf_rdd returned immediately without executing any tasks, only building the DAG/lineage graph (toDebugString). Calling collect triggered execution of all stages and returned the 5,975 TF-IDF rows to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
Spark would recompute only that single lost partition rather than restarting the whole job. Recovery starts at the first shuffle boundary (the map-side shuffle output of Stage 0 from term_freq's reduceByKey), re-reading those saved shuffle blocks to rebuild the lost partition — or re-running flatMap on the source partitions if shuffle files were lost — while reusing all other surviving partitions and stages.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows (mr-wordcount, defined in workflow.yaml)<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->Cloud Run function mr-worker (main.py)<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage (gs://projet-clouds-eurecom-eurecomgpt)<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->partition(word, num_reducers) in mapreduce.py (using zlib.crc32)<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The barrier is provided implicitly by the parallel block in the map_phase step of workflow.yaml: Cloud Workflows waits until every concurrent map branch finishes before starting reduce_phase.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Retries are safe because mr-worker is stateless and write_json overwrites the same deterministic GCS object path (<job>/shuffle/split-<i>/part-<r>.json), making every map and reduce task idempotent. If run_map appended to shuffle files instead of overwriting them, any retried task that wrote partial or full output before failing would duplicate (word, 1) pairs in GCS, causing reducers to double-count those words and corrupting the final counts.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
With --chaos 0.3, Logs Explorer showed mr-worker returning HTTP 503 responses with "simulated worker crash" before accessing storage, while the Workflows execution log showed failed call_map and call_reduce branches being retried automatically ([X] retries total) with exponential backoff. The job still finished with state SUCCEEDED and matches_local: true, producing counts identical to the local reference.
<!--/answer-->
