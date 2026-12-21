---
title: "Data Formats (FST vs. Parquet)"
parent: "Data Storage"
nav_order: 3
---

# Data Formats

Data formats across Attie Lab studies have evolved over time, in part based on
convention and convenience, and in part based on the need for fast and efficient access.

- [Core Formats in Use](#core-formats-in-use)
- [Parquet Files](#parquet-files)
- [Quick Comparison of FST and Parquet](#quick-comparison-of-fst-and-parquet)
- [Key Differences](#key-differences)

## Core Formats in Use

Data are usually collected in spreadsheets, often XLSX, and later cleaned up (often by hand) and stored as CSV. While this is convenient for researchers to inspect, these are slow.

Many files are also stored as
[RDS](https://r-statistics.co/readr-write_rds-in-R.html)
for faster access in R.

There are two other major storage formats:

- **`qtl2fst`**: Genotype files are complicated objects, having a 3-dimensional array for each chromosome. These can be stored as a large RDS file, but are more efficiently handled with [`qtl2fst`](https://kbroman.org/qtl2/assets/vignettes/qtl2fst.html). This stores each chromosome as a long-format FST database, with a controller file (RDS format). `qtl2fst` provides R S3 methods that extend the default method for `calc_genoprob` objects.
- **`sqlite`**: Used for SNP variants and related material. There are currently several million SNPs and other variants that are important for mapping, reconstructing haplotypes, and getting at gene function.

## Parquet Files

It has been suggested to move all data to
[Apache Parquet](https://parquet.apache.org/) format
to streamline data access.
This would have the advantage of fast access and
fewer individual files to manage.
Note that it would be possible to create a
`qtl2parquet` package and method for `calc_genoprob`
objects.

The choice between the `fst` package and Apache Parquet comes down to whether you are working purely within the R ecosystem or managing an open, multi-language big data pipeline. See also the Founder study S3/FST conventions in [FounderTools](https://byandell-sysgen.github.io/FounderTools/) and the Parquet migration schema in [`founder_diet_study/DEVELOPER.md`](https://github.com/AttieLab-Systems-Genetics/founder_diet_study/blob/master/DEVELOPER.md).

## Quick Comparison of FST and Parquet

This comparison was provided by Google Gemini.

| Feature | fst package | Apache Parquet |
| --- | --- | --- |
| Primary Language | R exclusively | Universal (Python, R, Java, C++, etc.) |
| Read/Write Speed | Extremely fast inside R (utilizes massive multi-threading) | Fast, but often slower than fst for native R operations |
| File Compression | Moderate (optimized for raw I/O throughput) | Excellent (highly compressed via dictionary-encoding) |
| Ecosystem Fit | Local R scripts, shiny apps, single-machine processing | Big data infrastructure (Spark, AWS S3, Cloud Data Lakes) |
| Random Access | Highly advanced (efficient row and column slicing) | Column-oriented slicing (poor random row access) |

---

## Key Differences

### 1. Performance and Use Case

- **`fst`**: Optimized for speed. It compiles directly into R and uses LZ4 or ZSTD compression to deliver lightning-fast read/write operations by utilizing multiple CPU cores. Benchmarks show that `fst` can be significantly faster than Parquet for processing massive R data frames locally. It also features true random access, allowing you to read specific row or column slices without loading the entire file into memory. [1, 2, 3, 4]
- **Apache Parquet**: Built primarily for analytical querying and storage efficiency in distributed systems. While exceptionally fast compared to text formats like CSV, it generally yields slower read/write cycles than `fst` on a single local machine using R. [2, 5]

### 2. Interoperability

- **`fst`**: Essentially an R silo—explicitly written for R data frames. Reading `.fst` files in Python or other tools requires spinning up an R interface, making it impractical for cross-language workflows. [1, 6]
- **Apache Parquet**: The industry standard for big data. Parquet integrates natively with Python (`pandas`/PyArrow), Spark, AWS Athena, DuckDB, and almost every modern data stack. [5, 7, 8]

### 3. File Size and Compression

- **`fst`**: Prioritizes raw CPU decompression speed over minimizing storage footprint. As a result, its files can be significantly larger than Parquet. [3, 7]
- **Apache Parquet**: Employs advanced dictionary encoding, bit-packing, and run-length encoding. It compresses the data heavily, saving substantial disk and network storage costs. [5, 7]

### 4. Summary Recommendation

- Choose **`fst`** if you are building an isolated R pipeline, local Shiny dashboard, or doing predictive modeling entirely in R, where you need to save and pull large data frames to/from your local SSD at maximum speed. [4, 9]
- Choose **Apache Parquet** if your data needs to be accessed by Python, passed to data engineers, or stored long-term in cloud buckets like AWS S3 or Google Cloud Storage. [5, 7]

### References

1. [Stack Overflow: Does the R arrow package have random access capability like fst?](https://stackoverflow.com/questions/71710435/does-the-r-arrow-package-have-anything-like-the-random-access-capability-of-the)
2. [Apache Jira: ARROW-6230](https://issues.apache.org/jira/browse/ARROW-6230)
3. [R-bloggers: fst — Fast Serialization of R Data Frames](https://www.r-bloggers.com/2017/02/fst-fast-serialization-of-r-data-frames/)
4. [fstpackage/fst on GitHub](https://github.com/fstpackage/fst)
5. [YouTube: Comparing different data storage formats](https://www.youtube.com/watch?v=EJ_kqkQ7vh8&t=478)
6. [Thiago Oliveira: Data Read/Write Performance](https://prof-thiagooliveira.netlify.app/post/data-read-write-performance/)
7. [Ursa Labs: Columnar Performance](https://ursalabs.org/blog/2019-10-columnar-perf/)
8. [Reddit r/Python: Comparing data storage formats](https://www.reddit.com/r/Python/comments/tver6p/i_made_a_video_comparing_different_data_storage/)
9. [Thiago Oliveira: Data Read/Write Performance](https://prof-thiagooliveira.netlify.app/post/data-read-write-performance/)
