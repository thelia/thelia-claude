# Sessions and database

## Session files

Thelia starts a session on every request: the kernel listener's warmup touches it and the language is written to it. Every anonymous visit, robots included, creates a session file.

On Debian and its derivatives `session.gc_probability` is `0`, and the `sessionclean` cron only cleans the `save_path` of `php.ini`. A shop that keeps its sessions in a project folder (such as `local/session`) is therefore never cleaned and accumulates tens of thousands of files a day, which slows down every session read.

Fix in operations with a scheduled purge, hourly:

```bash
find <session-dir> -maxdepth 1 -type f -name 'sess_*' -mmin +60 -delete
```

The age must exceed the useful life of a cart or a login, otherwise visitors lose them. Count the files before and after to size the problem.

Fewer sessions is the better fix: reduce the requests that reach PHP at all (see [http-and-cache.md](http-and-cache.md)).

## RewriteUrl error table

Before RewriteUrl 3.2.0, every 404 reads `rewriteurl_error_url` without an index and writes to it. On a table of hundreds of thousands of rows, each 404 is a full scan.

RewriteUrl 3.2.0:

- indexes `url_source`; the update does not create the index when one already starts with that column
- stops recording 404s of static files
- adds a purge command: `rewriteurl:purge-error-urls --days=N [--dry-run]`, which removes the rows not seen for N days and with no rule attached

Run it with `--dry-run` first and read the count.

## InnoDB buffer pool

Compare `innodb_buffer_pool_size` with the size of the data and indexes (`information_schema.TABLES`, `data_length + index_length`). A pool far smaller than the hot data means constant disk reads.

## Query cache

A query cache whose `Qcache_lowmem_prunes` approaches `Qcache_inserts` is counter-productive: it evicts as fast as it fills, and each write invalidates entries under a global lock. Turn it off (`query_cache_type = 0`, `query_cache_size = 0`) rather than enlarging it.
