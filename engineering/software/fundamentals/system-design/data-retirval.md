[← Back to system-design](./contents.md)

# Contents

- [Storage and Retrival](#storage-and-retrival)
  - [Database datastructures](#database-datastructures)
    - [Log](#log)
    - [Hash Indexes](#hash-indexes)

<br>
<br>
<br>



# Storage and Retrival

## Database datastructures

### Log

Log is an append-only sequence of records.

- It doesn’t have to be human-readable; it might be binary or anything.
- On a basic level, this is what many databases use to store the data (i.e. set the data).
- Example is appending the data to a file.
- Appending is very efficient.

### Hash Indexes

A hash index is a database data structure that uses a hash function to map search keys directly to storage locations (buckets), enabling constant-time $O(1)$ lookups for exact-match queries.

- Illustration: Assume the data is in the form of key-value pairs. The database stores this data in the log file (ex: CSV like format) indexed with an in-memory hash map where every key is mapped to a byte offset in the data file (i.e the location at which the value can be found).

  ![hash-index](./resources/images/hash-indexes.png)

- Updating the value for a key in the log file is done via append itself! Not by updating the entry of the key. Following are few advantages:
  - Appending and segment merging are sequential write operations, which are generally much faster than random writes, especially on magnetic spinning-disk hard drives.
  - Concurrency and crash recovery are much simpler if segment files are append-only or immutable. For example, you don’t have to worry about the case where a crash happened while a value was being overwritten
  - Merging old segments avoids the problem of data files getting fragmented over time.

- Segmentation is the process of breaking the log file into segments of certain size to avoid running out of disk space.
- Compaction is the process of throwing away duplicate keys in the log, and keeping only the most recent update for each key and merging the segment into a new file.
- Compaction is generally done in the background via multithreading, once completed the new merged segments handles the read requests.
- Each segment now has its own in-memory hash table, mapping keys to file offsets. In order to find the value for a key, we first check the most recent segment’s hash map; if the key is not present we check the second-most-recent segment, and so on.

* Considerations for implementation :
  - File format : It’s faster and simpler to use a binary format that first encodes the length of a string in bytes, followed by the raw string (without need for escaping).
  - Crash recovery : Hash maps are stored in temporary memory, rebuild new hashmaps from the log file or store the hash map data as snapshots in persistent memory.
  - Partially written records : The database may crash at any time, including halfway through appending a
    record to the log. Bitcask files include checksums, allowing such corrupted parts
    of the log to be detected and ignored.
  - Concurrency control : As writes are appended to the log in a strictly sequential order, a common imple‐
    mentation choice is to have only one writer thread. Data file segments are
    append-only and otherwise immutable, so they can be read concurrently by mul‐
    tiple threads.

* Limitations :
  - The hash table must fit in memory, so if you have a very large number of keys,
    you’re out of luck.
  - Range queries are not efficient. For example, you cannot easily scan over all keys
    between kitty00000 and kitty99999—you’d have to look up each key individu‐
    ally in the hash maps.
