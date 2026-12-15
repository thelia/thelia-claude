# Diagnosing a slow shop

## PHP-FPM access log

Enable an access log format that records the duration in milliseconds, the memory and the CPU percentage (`%{mili}d`, `%{kilo}M`, `%C` in `access.format`). Aggregate by class of request, not by URL:

- pages (`.html` and rewritten URLs)
- 404 answers
- static files that reached PHP (extension `.jpg`, `.png`, `.css`, `.js`, `.ico`...)
- LiveComponent calls (`/_components/`)

For each class, compute the request count, the median duration and the share of total CPU time. The class with the largest CPU share is the target, which is often not the one users complain about.

Check the column layout before aggregating. An optional field such as the authenticated user (`%u`) is empty for anonymous requests and shifts every later column when the log is split on whitespace. Detect the shift first (a numeric column that contains text, or the reverse), then aggregate.

## PHP-FPM slow log

Set `request_slowlog_timeout` and read `slowlog`. Group the traces by their dominant frame instead of reading them one by one:

- SQL (Propel or PDO execute)
- autoload (class loading, a cold opcache)
- `is_file` or `file_exists` calls
- session read (`session_start`, lock wait on the session file)
- the 404 path (the view listener rendering the not-found page)

A session read that dominates points to a session directory with too many files, see [sessions-and-database.md](sessions-and-database.md). A 404 frame that dominates points to static files reaching PHP, see [http-and-cache.md](http-and-cache.md).

## Refute before fixing

A suspicion is cheap to test. Example: a failing `is_file` appears in many slow traces and suggests slow storage. Time a million failing `is_file` calls in a loop: the cost is of the order of a microsecond, so storage is not the cause, the frame is only where the time is spent waiting for something else.

## Read the core

Before writing a ticket or a fix, read the code path that runs: the kernel listeners, what the front controller does on a miss, what a loop or a module does on every request. A measurement says where, the code says why.
