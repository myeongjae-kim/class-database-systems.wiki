# Project3: Buffer Management

## Table of contents

* [1\. Abstract](#1-abstract)
* [2\. Background knowledge](#2-background-knowledge)
  * [Buffer Cache](#buffer-cache)
  * [Replacement algorithm](#replacement-algorithm)
* [3\. How to solve](#3-how-to-solve)
  * [3\-1\. Objects to solve the problem](#3-1-objects-to-solve-the-problem)
    * [buf\_mgr\_t](#buf_mgr_t)
    * [frame\_object\_t](#frame_object_t)
* [4\. Result](#4-result)
    * [Sequential insertion/deletion of 100K records](#sequential-insertiondeletion-of-100k-records)
    * [Random insertion/deletion of 100K records](#random-insertiondeletion-of-100k-records)
* [5\. Possibility of Improvement](#5-possibility-of-improvement)


## [1. Abstract](#table-of-contents)

The objective of is project is implementing buffer manager in the disk based B+Tree which I implemented at before project.

## [2. Background knowledge](#table-of-contents)

### [Buffer Cache](#table-of-contents)

The buffer cache is used when a bottle neck is occurred because of the difference of speed. The main memory accessing speed is very faster than accessing the disk. The objective of buffer cache in this project is reducing disk I/O by managing room in main memory.

There is a assumption that a recently accessed page may be re-accessed in short time. This is called 'time loaclity'. Once a page is accessed from disk, the page will be stored in buffer cache which is in main memory for faster re-accessing.

There is another assumption that a near pages of accessed page may be accessed soon. This is called 'space locality'. We can utilize 'space locality' by implementing 'pre-fetch' which is storing near pages of accessed page in buffer cache.

### [Replacement algorithm](#table-of-contents)

The famous cache replacement algorithms are 'Least Recently Used(LRU)' and 'Most Recently Used(MRU)'. These have its own strength and weaknesses.

In general situation, we can expect that the LRU algorithm shows better performance than MRU because a least recently used page is evicted from buffer cache.

But there is a certain situation that the LRU shows worst performance. This situation is that accessing sequential pages iteratively yet the number of pages is slightly bigger than the size of the buffer cache. We can see 'zero cache hit' in this situation, so MRU algorithm shows much faster performance than the LRU.

In this project, the buffer manager uses the LRU algorithm.

## [3. How to solve](#table-of-contents)

This is a layered diagram of the DBMS that I implemented.

<img src="https://github.com/myeongjae-kim/class-database-systems/blob/master/img/layer.png" alt="The diagram of the DBMS" width="600px">

### [3-1. Objects to solve the problem](#table-of-contents)

#### [buf_mgr_t](#table-of-contents)

This is an object of managing buffer frames. Pages of the DB are accessed only through this object.

Its duty is two things. First is requesting and releasing buffer frames, and second is buffer page replacing. The replacement algorithm is LRU. I have implemented it by using doubly linked list that an element is inserted or deleted from both side of head and tail.

<img src="https://github.com/myeongjae-kim/class-database-systems/blob/master/img/buff_man.png" alt="The diagram of LRU list" width="600px">

**Initializing**

When initializing the buffer manager, pointers of every frame is inserted to list. 

**Frame Requesting**

If a page is requested, the buffer manager tries to find a requested page in the frame array. If a page is in frame array, a pin count of the frame is increased by one and the address of it is returned.

It a page is not in the frame array, the first element(frame) of the LRU list will be removed from the list. If the selected element(frame)'s dirty bit is set, page content will be written to disk. Here is the only point of eviction except shutting down of the DBMS.

**Frame releasing**

If an acquired frame is released, the buffer manager decreases its pin count by one. If the pin count is zero, this frame is inserted to the tail of the LRU list. If is it not zero, do nothing because this frame cannot be inserted to the LRU list.

#### frame_object_t

This is an inner object of the buffer manager. A frame is a wrapper of a page. This object has variables like 'is_dirty' or 'pin_count' which are used in buffer manager. This object is the most bottom of buffer manager layer. Accessing disk is occurred in the method 'read()' or 'write()' of this object.


## [4. Result](#table-of-contents)

The sequential insertion/deletion of 100K records with the buffer manager is at most **ten times faster** than without the buffer manager (when buffer size is 256). The random insertion/deletion of 100K records with the buffer manager is at most **2.23 times faster** than without it (when buffer size is 2048).

#### [Sequential insertion/deletion of 100K records](#table-of-contents)

Here is a chart. Elements are running time.

| buffer_size  | average | first_try | second_try | third_try |
| ------------ | ------- | --------- | ---------- | --------- |
| No Buffer    | 134.05  | 119.95    | 128.62     | 153.57    |
| 16 Buffers   | 20.47   | 21.33     | 20.22      | 19.85     |
| 64 Buffers   | 20.05   | 20.41     | 19.82      | 19.93     |
| 256 Buffers  | 13.90   | 13.87     | 13.97      | 13.87     |
| 1024 Buffers | 16.68   | 16.54     | 17.23      | 16.26     |
| 2048 Buffers | 23.74   | 24.05     | 23.48      | 23.68     |

<img src="https://github.com/myeongjae-kim/class-database-systems/blob/master/img/seq_100_with_no_buffer.png" alt="seq_100_with_no_buffer" width="600px">

We can see dramatic performance increase in sequential workload. As you can see, the best performace is shown at '256 buffers'. At below chart, 'No buffer' is removed so we can see the detailed performances of buffered insertion/deletion.

| buffer_size  | average | first_try | second_try | third_try |
| ------------ | ------- | --------- | ---------- | --------- |
| 16 Buffers   | 20.47   | 21.33     | 20.22      | 19.85     |
| 64 Buffers   | 20.05   | 20.41     | 19.82      | 19.93     |
| 256 Buffers  | 13.90   | 13.87     | 13.97      | 13.87     |
| 1024 Buffers | 16.68   | 16.54     | 17.23      | 16.26     |
| 2048 Buffers | 23.74   | 24.05     | 23.48      | 23.68     |

<img src="https://github.com/myeongjae-kim/class-database-systems/blob/master/img/seq_100.png" alt="seq_100_buffer" width="600px">

From '1024 buffers', running time is increased because there is a trade of cache hit ratio and buffer managing overhead. The bigger the buffer size is, the cache hit ratio will be increased, but the needed time of searching certain page in the buffers will be increased too.

#### [Random insertion/deletion of 100K records](#table-of-contents)

We can see different chart in random workload.

| buffer_size  | average | first_try | second_try | third_try |
| ------------ | ------- | --------- | ---------- | --------- |
| No buffer    | 154.98  | 143.77    | 161.75     | 159.41    |
| 16 Buffers   | 183.71  | 177.87    | 193.03     | 180.23    |
| 64 Buffers   | 152.88  | 155.45    | 151.61     | 151.59    |
| 256 Buffers  | 134.24  | 119.51    | 144.66     | 138.56    |
| 1024 Buffers | 88.90   | 79.85     | 96.07      | 90.78     |
| 2048 Buffers | 69.05   | 60.59     | 71.51      | 75.05     |
| 8192 Buffers | 82.96   | 84.83     | 79.56      | 84.5      |

<img src="https://github.com/myeongjae-kim/class-database-systems/blob/master/img/ran_100.png" alt="ran_100_buffer" width="600px">

Generally the cache hit ratio of random workload is lower than that of sequential workload. In '16 buffers', buffer managing overhead is bigger than the benefit of using buffer, so it is slower than 'no buffer'. You can see best performance in '2048' buffers. In the same reason with sequential workload, the running time is increased from '8192' buffers.

## [5. Possibility of Improvement](#table-of-contents)

If the buffer managing overhead can be reduced, we can get a faster DBMS. When searching a page in buffer we iterate whole LRU list. If we use 'hash' or 'bloom filters' at checking page existence in buffer, the overhead will be reduced.
