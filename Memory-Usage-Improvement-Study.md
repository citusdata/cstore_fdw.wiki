# Objective
Improve memory usage performance of cstore_fdw based on findings outlined in document at [Memory Usage Improvement Document](https://github.com/citusdata/cstore_fdw/wiki/Memory-Usage-Improvement).

This document will contain the discussion and rationale behind upcoming modifications.

# Preliminary Work
A test bed is created with following setup.
* Single node citusdb (master only)
* amazon customer review data (1999) with 1172645 rows and 12 columns
* cstore_fdw with stripe size = 150000, and block size = 10000,
* 2 cstore tables customer_reviews, and customer_reviews_compressed
* data size on disk 67B (compressed), 264MB (uncompressed)
* uncompressed stripe size is approximately 33MB on disk.

## Measurements
A macro is used to log process memory usage using `mstats()`
a macro is defined as follows
`#define CSTORE_LOGMEM(msg) ( \
		{struct mstats ms = mstats(); \
		ereport(WARNING, (errmsg(msg " bytes used : %d", (int)(ms.bytes_used))));\
		})`

Data is inserted into both tables using `copy` function from csv file. Traces are put inside `LoadFilteredStripeData()` to log memory usage before and after the stripe load. Following query is executed so that it will cause reading of all stripes and their column values.  `copy (select * from customer_reviews) to '/dev/null';`

Average additional memory used per stripe load is 65MB for uncompressed and 67MB for compressed case. This includes metadata allocated for stripe/block skipping, and exists array for each row/column. 

