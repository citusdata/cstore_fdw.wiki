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

```C 
#define CSTORE_LOGMEM(msg) ( \
    {struct mstats ms = mstats(); \
    ereport(WARNING, (errmsg(msg " bytes used : %d", (int)(ms.bytes_used))));\
    })
```





Data is inserted into both tables using `copy` function from csv file. Traces are put inside `LoadFilteredStripeData()` to log memory usage before and after the stripe load. Following query is executed so that it will cause reading of all stripes and their column values.  `copy (select * from customer_reviews) to '/dev/null';`

Average additional memory used per stripe load is 65MB for uncompressed and 67MB for compressed case. This includes metadata allocated for stripe/block skipping, and exists array for each row/column. 


## Read optimization
### Description
`LoadFilteredStripeData()` function reads all stripe's data into memory. It uncompresses the data if necessary. A proposed change here is to leave data in serialized format as it is and deserialize it only when needed. Savings in this will be more visible with compressed data. 

In the test case, there are 150 000 x 12 = 1 800 000 `Datum` memory is allocated in addition to deserialized data. It takes 14.4MB of memory by itself. If we only deserialize/uncompress one block at a time we could reduce this usage to 10 000 x 12 x 8 = 960K (10% of original overhead or 13.4MB savings). There could be some additional memory usage due to additional metadata to be kept.

When relevant changes are made on the code. Following results are observed. 

| Type | Memory Usage  (before) | Memory Usage (After)| Difference |
| ---- | ---------------------: | --------------------:| ----------: |
| uncompressed | 65MB | 51MB| -14MB |
| compressed | 67MB | 20MB| -47MB |

This result was compatible with the expectation. We should be able reduce uncompressed case memory usage little bit more by optimizing memory use on `exists` data structure and other metadata.

### Implementation
Stripe data is organized in `StripeData->ColumnData->ColumnBlockData` order. 
```C
typedef struct ColumnBlockData
{
	bool *existsArray;
	Datum *valueArray;
} ColumnBlockData;

typedef struct ColumnData
{
	ColumnBlockData **blockDataArray;
} ColumnData;

typedef struct StripeData
{
	uint32 columnCount;
	uint32 rowCount;
	ColumnData **columnDataArray;
} StripeData;

```


`LoadFilteredStripeData()` function calls `LoadColumnData()` which in turn loads each block of a column. This function uncompresses, and deserializes data as `Datum[]`. We removed this functionality and kept the serialized data in new field `ColumnBlockData->rawData`, `ColumnBlockData->valueArray` is left `NULL`. 
Uncompress/deserialization is left to later stage. 

A function `SetActiveBlock(ColumnData* columnData, uint64 blockIndex)` is introduced to make sure currently needed data is deserialized before being accessed inside `ReadStripeNextRow()`. New function basically checks if requested block is the same as block previously deserialized, if it is then returns. Otherwise, it frees the old `ColumnBlockData->valueArray`, sets it to `NULL`; decompresses/deserializes requested block data into `ColumnBlockData->valueArray' from 'ColumnBlockData->rawData'.

`compressionType` attribute is needed at to uncompress, and 4 additional attributes (`rowCount, typeByValue, typeLength, typeAlign`) are needed to deserialize raw data. There fields are introduced into `ColumnBlockData` at present state.  There is an index variable introduced to `ColumnData` struct to keep index of current deserialized block.

After the changes above data structures looks like 
 
 ```C
typedef struct ColumnBlockData
{
	bool *existsArray;
	Datum *valueArray;
	StringInfo rawData;
	CompressionType valueCompressionType;
	uint32 rowCount;
	bool typeByValue;
	int typeLength;
	char typeAlign;
} ColumnBlockData;

typedef struct ColumnData
{
	ColumnBlockData **blockDataArray;
} ColumnData;

typedef struct StripeData
{
	uint32 columnCount;
	uint32 rowCount;
	ColumnData **columnDataArray;
} StripeData;

```


`ColumnBlockData` structure is polluted with additional state data. Attributes `typeByValue, typeLength, and typeAlign` could be retrieved from TupleDescriptor. `TupleDescriptor` is available at both TableReadState and TableWriteState. Attributes `rowCount and compressionType` are available at `ColumnBlockSkipNode` structure which is a part of `StripeSkipList`. This data is available via TableWriteState but not in TableReadState.

We could also have two versions of `ColumnBlockData` for serialized and deserialized fashion. We could have `DeserializedColumnBlockData` as a part of TableReadState (and TableWriteState for writing). `ColumnBlockData` would only contain serialized versions of value (and exist) data.


 ```C
typedef struct DeserializedColumnBlockData
{
	bool *existsArray;
	Datum *valueArray;
	StringInfo uncompressedDataBuffer;
} DeserializedColumnBlockData;


typedef struct ColumnBlockData
{
	StringInfo serializedExistsArray;
	StringInfo serializedValueArray;
	CompressionType valueCompressionType;
	uint32 rowCount;
} ColumnBlockData;

typedef struct ColumnData
{
	ColumnBlockData **blockDataArray;
} ColumnData;

typedef struct StripeData
{
	uint32 columnCount;
	uint32 rowCount;
	ColumnData **columnDataArray;
	DeserializedColumnBlockData **deserializedColumnBlockData;
	int32  deserializedBlockIndex;
} StripeData;

```

Currently accessed block is deserialized and accessible inside `StripeData` structure. `StripeData` also contains the block index to keep track of deserialization. 

`DeserializedColumnBlockData->existsArray` and  `DeserializedColumnBlockData->valueArray` memory storage is allocated once when the stripe is being loaded, all block reloads use the same memory for those arrays. This will reduce allocations of big memory chunks (80KB for exist array, 80KB value array) at each block reload.

Note that there is an additional member  `uncompressedDataBuffer` in `DeserializedColumnBlockData` struct. It is needed to keep track of buffer of uncompressed data since `Datum`s inside valueArray contain references to original data. It needs to be freed/realloced during block reloads at this time. Further improvement would be to reuse previously allocated memory, and grow it if needed. That would require some changes in existing decompression code. 
### Code Changes
Few changes are needed
* Remove uncompress/deserialization parts from `LoadColumnData()` function and keep the data as it was read from disk. It will also need to record compression type and number of rows in the data block.
* add a function to decompress/deserialize block data for target block. This function needs to be called inside `CStoreReadNextRow()` function just before `ReadStripeNextRow()` to make sure target block data is available for accessing.