# Project3: Buffer Management

## 0. Table of contents
1. [Abstract](#1-abstract)
2. [Background Knowledge](#2-background-knowledge)
   - [Atomic Snapshot](#atomic-snapshot)
   - [Clean Double Collect](#clean-double-collect)
   - [Make it Wait Free](#make-it-wait-free)
3. [How to solve](#3-how-to-solve)
   1. [Classes to solve the problem](#3-1-classes-to-solve-the-problem)
      - [snapshot_t](#snapshot_t)
      - [stamped_snap_t](#stamped_snap_t)
      - [WFSnapshot_t](#wfsnapshot_t)
4. [Result](#4-result)

## 1. Abstract

The objective of is project is implementing buffer manager in the disk based B+Tree which I implemented at before project.

## 2. Background knowledge

### Buffer Cache

### Replacement algorithm

## 3. How to solve

This is a layered diagram of the DBMS that I implemented.

![The diagram of the DBMS](./diagram/layer.png)

### 3-1. Objects to solve the problem

#### buf_mgr_t

This is an object of managing buffer frames. Pages of the DB are accessed only through this object.

Its duty is two things. First is requesting and releasing buffer frames, and second is buffer page replacing. The replacement algorithm is LRU. I have implemented it by using doubly linked list that an element is inserted or deleted from both side of head and tail.

![The diagram of LRU list](./diagram/buff_man.png)

**Initializing**

When initializing the buffer manager, pointers of every frame is inserted to list. 

**Frame Requesting**

If a page is requested, the buffer manager tries to find a requested page in the list from the tail. If the requested page is not in the list, the first element of list will be removed from the list. If a dirty bit of the first element which is selected is set, page content will be written to disk.

**Frame releasing**

If an acquired frame is released, the buffer manager checks its pin count. If the pin count is zero, this frame is inserted to the tail of the LRU list.

#### frame_object_t

This is an inner object of the buffer manager. A frame is a wrapper of a page. This object has variables like 'is_dirty' or 'pin_count' which are used in buffer manager. This object is the most bottom of buffer manager layer. Accessing disk is occurred in the method 'read()' or 'write()' of this object.


## 4. Result



**\# of threads a cpu can handle: 48 (24 cores * 2 (hyperthreading))**

| thread_num | first_try | second_try | third_try | fourth_try |
| ---------- | --------- | ---------- | --------- | ---------- |
| 1          | 145233584 | 144769195  | 145891657 | 145927639  |
| 2          | 142425652 | 145481460  | 142923102 | 143546631  |
| 4          | 91083404  | 89566675   | 88104561  | 92145322   |
| 8          | 105104412 | 108549548  | 104139047 | 106465647  |
| 16         | 46747033  | 44841679   | 45815768  | 46667219   |
| 32         | 55472901  | 55273366   | 55351919  | 54959966   |

![Chart](https://hconnect.hanyang.ac.kr/2017_ITE4065_10074/2017_ITE4065_2012027390/raw/master/project3/chart/snapshot_chart_40.png)

Generally, throughput is decreased if the number of threads is increased. But eight threads' thoroughput is bigger than four threads' and 32 threads' throughput is bigger than 16 threads'. This is because the # of threads that a CPU can handle concurrently is bigger than the # of threads. If the # of threads is bigger than the # of threads concurrently run on the CPU, the graph will show no increase.

Below is the result when the # of cores is just four.

**\# of cores of my labtop: 4 (no hyperthreading).**

| thread_num | first_try | second_try | third_try | fourth_try |
| ---------- | --------- | ---------- | --------- | ---------- |
| 1          | 94423421  | 95354458   | 98160371  | 97062241   |
| 2          | 111293509 | 90894267   | 92427571  | 91468123   |
| 4          | 63790462  | 55463272   | 54343774  | 54138055   |
| 8          | 28394455  | 26547896   | 26161737  | 26091161   |
| 16         | 14397366  | 14791636   | 14848807  | 14416742   |
| 32         | 7183046   | 6985252    | 6987444   | 6886223    |

![](https://hconnect.hanyang.ac.kr/2017_ITE4065_10074/2017_ITE4065_2012027390/raw/master/project3/chart/snapshot_char_4.png)

Now we can see the descending chart.

The reason of the high throughput of 'first_try' may be the temperature of CPU. My labtop has no cooling fan so the temperatur of CPU rapidly increases. In the start, the CPU temperature was not high, so the throughputs are bigger than other tries. The 2nd, 3rd, 4th tries' result is quite similar.