JASS_anytime produces a load of stats, here's what they mean:

## Threads
The total number of threads used for searching

## Queries
The total number of queries in the query file

## Total wall time
Total time searching including starting and stopping threads, allocating memory, and serialising results.  Excluded I/O time.

## Total CPU wall time
Total time spend searching, but excluding thread start and stop time, and excluding memory allocation time.  This also excludes time serialising the results lists.

## Total time excluding I/O (per query)
The total CPU wall time divided by the number of queries.
